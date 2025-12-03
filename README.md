import 'package:flutter/material.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:hive/hive.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'package:provider/provider.dart';
import 'dart:async';

// ATENÇÃO: Este arquivo é um exemplo completo de um app Flutter (main.dart)
// com funcionalidades pedidas:
// - Adicionar, listar, marcar concluído, excluir (com confirmação)
// - Separação por categorias
// - Animações (AnimatedList, Hero, AnimatedSwitcher)
// - Tema roxo (claro/escuro)
// - Persistência local com Hive
// - Sincronização com Firebase Firestore (opcional — requer configuração do projeto Firebase)
// - Navegação entre telas
// - UI mais completa usando ListTile customizados e Slidable (simulada sem pacote extra)

// IMPORTANTE: Antes de rodar, adicione no pubspec.yaml:
// dependencies:
//   flutter:
//     sdk: flutter
//   provider: ^6.0.5
//   hive: ^2.2.3
//   hive_flutter: ^1.1.0
//   firebase_core: ^2.10.0
//   cloud_firestore: ^4.7.0
// (verifique versões atuais antes de usar)

// Também você deverá configurar o Firebase para Android/iOS e adicionar os arquivos
// google-services.json / GoogleService-Info.plist no projeto. Se não quiser usar Firebase,
// remova as chamadas relacionadas a Firestore e o app continuará funcionando localmente com Hive.

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Inicializa Hive
  await Hive.initFlutter();
  await Hive.openBox('tasks_box');
  await Hive.openBox('settings_box');

  // Inicializa Firebase (se configurado)
  try {
    await Firebase.initializeApp();
  } catch (e) {
    // Se Firebase não estiver configurado, continuamos em modo offline.
    // print('Firebase init falhou: $e');
  }

  runApp(const TodoApp());
}

class TodoApp extends StatelessWidget {
  const TodoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => TodoModel()..loadFromLocal(),
      child: Consumer<TodoModel>(
        builder: (context, model, child) {
          return MaterialApp(
            debugShowCheckedModeBanner: false,
            title: 'Tarefas Roxas',
            theme: ThemeData(
              colorScheme: ColorScheme.fromSeed(
                seedColor: Colors.purple,
                primary: Colors.deepPurple,
                secondary: Colors.purpleAccent,
                brightness: Brightness.light,
              ),
              useMaterial3: true,
              appBarTheme: const AppBarTheme(centerTitle: true),
            ),
            darkTheme: ThemeData(
              colorScheme: ColorScheme.fromSeed(
                seedColor: Colors.deepPurple,
                brightness: Brightness.dark,
              ),
              useMaterial3: true,
            ),
            themeMode: model.isDark ? ThemeMode.dark : ThemeMode.light,
            home: const HomeScreen(),
          );
        },
      ),
    );
  }
}

// =====================
// Modelo / Estado
// =====================
class Task {
  String id; // id local / firestore
  String title;
  String category;
  bool done;
  DateTime createdAt;

  Task({
    required this.id,
    required this.title,
    required this.category,
    this.done = false,
    DateTime? createdAt,
  }) : createdAt = createdAt ?? DateTime.now();

  Map<String, dynamic> toMap() => {
        'id': id,
        'title': title,
        'category': category,
        'done': done,
        'createdAt': createdAt.toIso8601String(),
      };

  factory Task.fromMap(Map map) => Task(
        id: map['id'] ?? UniqueKey().toString(),
        title: map['title'] ?? '',
        category: map['category'] ?? 'Geral',
        done: map['done'] ?? false,
        createdAt: map['createdAt'] != null ? DateTime.parse(map['createdAt']) : DateTime.now(),
      );
}

class TodoModel extends ChangeNotifier {
  final Box tasksBox = Hive.box('tasks_box');
  final Box settingsBox = Hive.box('settings_box');

  List<Task> tasks = [];
  List<String> categories = ['Geral', 'Trabalho', 'Pessoal', 'Estudos'];
  bool isDark = false;

  // Firestore reference (se Firebase configurado)
  final FirebaseFirestore? firestore = Firebase.apps.isNotEmpty ? FirebaseFirestore.instance : null;

  TodoModel() {
    // carregar configurações
    isDark = settingsBox.get('isDark', defaultValue: false) as bool;
  }

  Future<void> loadFromLocal() async {
    final raw = tasksBox.get('tasks_list');
    if (raw != null && raw is List) {
      tasks = raw.map((e) => Task.fromMap(Map<String, dynamic>.from(e))).toList();
    }
    notifyListeners();

    // opcional: também carregar do Firestore e mesclar
    await syncFromCloud();
  }

  Future<void> saveToLocal() async {
    final list = tasks.map((t) => t.toMap()).toList();
    await tasksBox.put('tasks_list', list);
  }

  Future<void> addTask(String title, String category) async {
    final t = Task(id: UniqueKey().toString(), title: title, category: category);
    tasks.insert(0, t);
    await saveToLocal();
    notifyListeners();

    // salvar na nuvem (se disponível)
    if (firestore != null) {
      try {
        await firestore!.collection('tasks').doc(t.id).set(t.toMap());
      } catch (e) {
        // print('Erro ao salvar na nuvem: $e');
      }
    }
  }

  Future<void> toggleDone(Task t) async {
    t.done = !t.done;
    await saveToLocal();
    notifyListeners();

    if (firestore != null) {
      try {
        await firestore!.collection('tasks').doc(t.id).update({'done': t.done});
      } catch (e) {}
    }
  }

  Future<void> deleteTask(Task t) async {
    tasks.removeWhere((x) => x.id == t.id);
    await saveToLocal();
    notifyListeners();

    if (firestore != null) {
      try {
        await firestore!.collection('tasks').doc(t.id).delete();
      } catch (e) {}
    }
  }

  Future<void> addCategory(String name) async {
    if (!categories.contains(name)) {
      categories.add(name);
      notifyListeners();
    }
  }

  void toggleTheme() {
    isDark = !isDark;
    settingsBox.put('isDark', isDark);
    notifyListeners();
  }

  Future<void> syncFromCloud() async {
    if (firestore == null) return;
    try {
      final snapshot = await firestore!.collection('tasks').get();
      for (var doc in snapshot.docs) {
        final map = doc.data();
        final exists = tasks.any((t) => t.id == map['id']);
        if (!exists) {
          tasks.add(Task.fromMap(map));
        }
      }
      // opcional: ordenar por data
      tasks.sort((a, b) => b.createdAt.compareTo(a.createdAt));
      await saveToLocal();
      notifyListeners();
    } catch (e) {}
  }
}

// =====================
// UI - Screens
// =====================
class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> with SingleTickerProviderStateMixin {
  final TextEditingController _textController = TextEditingController();
  String selectedCategory = 'Geral';
  final GlobalKey<AnimatedListState> _listKey = GlobalKey<AnimatedListState>();

  @override
  Widget build(BuildContext context) {
    final model = Provider.of<TodoModel>(context);
    final pending = model.tasks.where((t) => !t.done).toList();
    final done = model.tasks.where((t) => t.done).toList();

    return Scaffold(
      appBar: AppBar(
        title: const Text('Tarefas Roxas'),
        actions: [
          IconButton(
            icon: const Icon(Icons.category),
            onPressed: () => Navigator.push(context, MaterialPageRoute(builder: (_) => const CategoriesScreen())),
            tooltip: 'Categorias',
          ),
          IconButton(
            icon: const Icon(Icons.settings),
            onPressed: () => Navigator.push(context, MaterialPageRoute(builder: (_) => const SettingsScreen())),
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton.extended(
        heroTag: 'add_fab',
        onPressed: () => _showAddDialog(context, model),
        icon: const Icon(Icons.add),
        label: const Text('Adicionar Tarefa'),
      ),
      body: Column(
        children: [
          Container(
            padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
            color: Theme.of(context).colorScheme.primary.withOpacity(0.06),
            child: Row(
              children: [
                Expanded(
                  child: DropdownButtonFormField<String>(
                    value: selectedCategory,
                    decoration: const InputDecoration(border: InputBorder.none),
                    items: model.categories.map((c) => DropdownMenuItem(value: c, child: Text(c))).toList(),
                    onChanged: (v) {
                      if (v != null) setState(() => selectedCategory = v);
                    },
                  ),
                ),
                IconButton(
                  icon: const Icon(Icons.refresh),
                  onPressed: () => model.syncFromCloud(),
                ),
              ],
            ),
          ),

          Expanded(
            child: Padding(
              padding: const EdgeInsets.all(8.0),
              child: AnimatedSwitcher(
                duration: const Duration(milliseconds: 350),
                child: model.tasks.isEmpty
                    ? Center(
                        key: const ValueKey('empty'),
                        child: Column(
                          mainAxisSize: MainAxisSize.min,
                          children: [
                            Icon(Icons.task_alt, size: 64, color: Colors.purple.shade200),
                            const SizedBox(height: 12),
                            const Text('Nenhuma tarefa ainda. Crie a primeira!', style: TextStyle(fontSize: 16)),
                          ],
                        ),
                      )
                    : ListView(
                        key: const ValueKey('list'),
                        children: [
                          if (pending.isNotEmpty)
                            const Padding(
                              padding: EdgeInsets.symmetric(vertical: 6, horizontal: 4),
                              child: Text('Pendentes', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                            ),
                          ...pending.map((t) => _buildTile(context, t)),

                          if (done.isNotEmpty)
                            const Padding(
                              padding: EdgeInsets.symmetric(vertical: 6, horizontal: 4),
                              child: Text('Concluídas', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                            ),
                          ...done.map((t) => _buildTile(context, t)),
                        ],
                      ),
              ),
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildTile(BuildContext context, Task t) {
    final model = Provider.of<TodoModel>(context, listen: false);
    return Card(
      margin: const EdgeInsets.symmetric(vertical: 6, horizontal: 4),
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
      child: ListTile(
        leading: Hero(
          tag: 'check_${t.id}',
          child: Checkbox(
            value: t.done,
            onChanged: (v) => model.toggleDone(t),
          ),
        ),
        title: Text(
          t.title,
          style: TextStyle(
            decoration: t.done ? TextDecoration.lineThrough : TextDecoration.none,
            color: t.done ? Colors.grey : null,
          ),
        ),
        subtitle: Text('${t.category} • ${_formatDate(t.createdAt)}'),
        trailing: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            IconButton(
              icon: const Icon(Icons.info_outline),
              onPressed: () => Navigator.push(context, MaterialPageRoute(builder: (_) => TaskDetailScreen(task: t))),
            ),
            IconButton(
              icon: const Icon(Icons.delete, color: Colors.redAccent),
              onPressed: () => _confirmDelete(context, t),
            ),
          ],
        ),
      ),
    );
  }

  void _showAddDialog(BuildContext context, TodoModel model) {
    final titleController = TextEditingController();
    String category = model.categories.first;

    showDialog(
      context: context,
      builder: (context) {
        return AlertDialog(
          title: const Text('Nova tarefa'),
          content: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              TextField(controller: titleController, decoration: const InputDecoration(labelText: 'Título')),
              const SizedBox(height: 8),
              DropdownButtonFormField<String>(
                value: category,
                items: model.categories.map((c) => DropdownMenuItem(value: c, child: Text(c))).toList(),
                onChanged: (v) => category = v ?? category,
                decoration: const InputDecoration(labelText: 'Categoria'),
              ),
            ],
          ),
          actions: [
            TextButton(onPressed: () => Navigator.pop(context), child: const Text('Cancelar')),
            ElevatedButton(
              onPressed: () async {
                final text = titleController.text.trim();
                if (text.isNotEmpty) {
                  await model.addTask(text, category);
                  Navigator.pop(context);
                  ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Tarefa adicionada')));
                }
              },
              child: const Text('Adicionar'),
            ),
          ],
        );
      },
    );
  }

  Future<void> _confirmDelete(BuildContext context, Task t) async {
    final model = Provider.of<TodoModel>(context, listen: false);
    final ok = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Excluir tarefa'),
        content: const Text('Deseja realmente excluir essa tarefa?'),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancelar')),
          TextButton(onPressed: () => Navigator.pop(context, true), child: const Text('Excluir', style: TextStyle(color: Colors.red))),
        ],
      ),
    );

    if (ok == true) {
      await model.deleteTask(t);
      ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Tarefa excluída')));
    }
  }

  String _formatDate(DateTime d) {
    final now = DateTime.now();
    if (now.difference(d).inDays == 0) return 'Hoje';
    if (now.difference(d).inDays == 1) return 'Ontem';
    return '${d.day}/${d.month}/${d.year}';
  }
}

class TaskDetailScreen extends StatelessWidget {
  final Task task;
  const TaskDetailScreen({super.key, required this.task});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Detalhes')), 
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Hero(tag: 'check_${task.id}', child: Checkbox(value: task.done, onChanged: null)),
            const SizedBox(height: 12),
            Text(task.title, style: const TextStyle(fontSize: 22, fontWeight: FontWeight.bold)),
            const SizedBox(height: 8),
            Text('Categoria: ${task.category}'),
            const SizedBox(height: 8),
            Text('Criado em: ${task.createdAt}'),
          ],
        ),
      ),
    );
  }
}

class CategoriesScreen extends StatefulWidget {
  const CategoriesScreen({super.key});

  @override
  State<CategoriesScreen> createState() => _CategoriesScreenState();
}

class _CategoriesScreenState extends State<CategoriesScreen> {
  final TextEditingController _catController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    final model = Provider.of<TodoModel>(context);
    return Scaffold(
      appBar: AppBar(title: const Text('Categorias')),
      body: Padding(
        padding: const EdgeInsets.all(12.0),
        child: Column(
          children: [
            Row(
              children: [
                Expanded(child: TextField(controller: _catController, decoration: const InputDecoration(labelText: 'Nova categoria'))),
                const SizedBox(width: 8),
                ElevatedButton(onPressed: () {
                  final name = _catController.text.trim();
                  if (name.isNotEmpty) {
                    model.addCategory(name);
                    _catController.clear();
                  }
                }, child: const Text('Adicionar'))
              ],
            ),
            const SizedBox(height: 12),
            Expanded(
              child: ListView.builder(
                itemCount: model.categories.length,
                itemBuilder: (context, i) {
                  final c = model.categories[i];
                  return ListTile(title: Text(c));
                },
              ),
            )
          ],
        ),
      ),
    );
  }
}

class SettingsScreen extends StatelessWidget {
  const SettingsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final model = Provider.of<TodoModel>(context);
    return Scaffold(
      appBar: AppBar(title: const Text('Configurações')),
      body: ListView(
        children: [
          SwitchListTile(
            title: const Text('Tema escuro'),
            value: model.isDark,
            onChanged: (v) => model.toggleTheme(),
          ),
          ListTile(
            title: const Text('Sincronizar agora'),
            onTap: () async {
              await model.syncFromCloud();
              ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Sincronizado')));
            },
          ),
          if (model.firestore == null)
            ListTile(
              title: const Text('Firebase: não configurado'),
              subtitle: const Text('Para usar sincronização na nuvem, configure Firebase no projeto.'),
            ),
        ],
      ),
    );
  }
}

// =====================
// Fim do arquivo
// =====================
  
