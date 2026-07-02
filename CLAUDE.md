# CLAUDE.md — Projet Solon

## Contexte du Projet

**Solon** est une application Python d'analyse sémantique de documents Word (DOCX). Elle extrait le contenu textuel et les métadonnées de style d'un document, encode les tokens en vecteurs sémantiques via un modèle d'embedding local, puis construit et visualise un graphe de relations sémantiques entre ces tokens.

**Objectif principal :** mesurer la proximité sémantique entre fragments textuels issus de documents juridiques ou structurés, en combinant analyse de style DOCX, embeddings neuronaux et théorie des graphes.

**Flux de traitement :**
```
Fichier DOCX
    └─► office_service  →  tokens + métadonnées de style
            └─► module_embedding  →  vecteurs 768 dimensions (np.ndarray)
                    └─► module_graph  →  graphe NetworkX (nœuds = tokens, arêtes = similarité cosinus)
                            └─► PNG / GraphML
```

**Fonctionnalités principales :**
- Génération d'UUID v8 (RFC 9562) avec horodatage 48 bits embarqué
- Extraction de fichiers DOCX (XML natif via `zipfile`) : pages, titres, styles, tokens
- Encodage de texte en embeddings 768 dimensions (inférence ONNX locale, pas d'appel réseau)
- Construction de graphes sémantiques pondérés par similarité cosinus (NetworkX)
- Visualisation PNG et persistance GraphML des graphes
- Calcul de similarité cosinus entre phrases ou graphes entiers

**Modèle local :** `models/BAAI/bge-base-en-v1.5/` — ne pas versionner, ne pas déplacer.

---

## Architecture du Code

```
Solon/
├── src/                            # Code source applicatif
│   ├── __init__.py
│   ├── main.py                     # Classe Main — orchestre tous les services
│   ├── dataobject/                 # Dataclasses partagées (DTO entre services)
│   │   ├── __init__.py
│   │   └── docx_obj.py             # Docx_obj : métadonnées + XML brut d'un DOCX
│   ├── uuid_service/               # Génération UUID v8 (RFC 9562)
│   │   ├── __init__.py
│   │   ├── interfaces.py           # IUuidGenerator (ABC)
│   │   └── uuid.py                 # Uuid_manager
│   ├── office_service/             # Lecture et parsing de fichiers DOCX
│   │   ├── __init__.py
│   │   ├── docx_interfaces.py      # IDocxService (ABC)
│   │   └── docx.py                 # Docx_manager
│   ├── module_embedding/           # Embedding sémantique (ONNX + HuggingFace tokenizer)
│   │   ├── __init__.py
│   │   ├── embedding_interface.py  # EmbeddingInterface (ABC)
│   │   └── embedding_manager.py    # EmbeddingManager
│   ├── module_graph/               # Graphes sémantiques (NetworkX)
│   │   ├── __init__.py
│   │   ├── graph_interface.py      # GraphInterface (ABC)
│   │   └── graph_manager.py        # GraphManager
│   └── ihm/                        # Interface graphique (PyQt5)
│       ├── __init__.py
│       ├── ihm_interface.py        # IhmInterface (ABC) : show_message, display_image
│       ├── main_window.py          # MainWindow (QMainWindow) — fenêtre principale
│       ├── widgets/
│       │   ├── __init__.py
│       │   ├── tree_widget.py      # SolonTreeWidget — arbre chargé depuis tree.xml
│       │   └── image_viewer.py     # ImageViewer — visionneuse avec mise à l'échelle
│       └── resources/
│           ├── menu.xml            # Définition du menu (menus > menu > action)
│           └── tree.xml            # Arborescence du panneau gauche
├── test/                           # Tests unitaires (miroir de src/)
│   ├── test_uuid.py                # Tests de Uuid_manager
│   └── ihm/
│       ├── __init__.py
│       └── test_main_window.py     # Tests MainWindow, SolonTreeWidget, ImageViewer
├── models/                         # Modèles ML locaux (ne pas versionner)
│   └── BAAI/bge-base-en-v1.5/
├── conftest.py                     # Injecte src/ dans sys.path pour pytest
└── CLAUDE.md
```

### Pattern architectural : Injection de dépendances + Stratégie

`Main` déclare ses dépendances avec les types interfaces et injecte les implémentations concrètes dans `__init__` :

```python
# src/main.py
self.uuid_service: IUuidGenerator = Uuid_manager()
self.graph_service: GraphInterface = GraphManager()
```

Pour substituer une implémentation (mock de test, nouveau backend), on remplace uniquement l'implémentation concrète — `Main` et les autres services ne changent pas.

### API publique des modules existants

| Module | Interface | Méthodes publiques clés |
|---|---|---|
| `uuid_service` | `IUuidGenerator` | `generate_v8() → str`, `get_time_from_uuid(uuid_str) → float` |
| `office_service` | `IDocxService` | `load_file(path) → Docx_obj`, `get_page_count()`, `list_headings()`, `list_styles()`, `parse_style_token()` |
| `module_embedding` | `EmbeddingInterface` | `initialize_model()`, `encode(token) → np.ndarray`, `cosine_similarity(a, b) → float` |
| `module_graph` | `GraphInterface` | `build_graph(tokens, embeddings) → nx.Graph`, `draw_graph()`, `compute_similarity()`, `save_as_graphml()`, `load_from_graphml()` |
| `ihm` | `IhmInterface` | `show_message(text, seconds)`, `display_image(file_path)` |

### Dataobject partagé

`Docx_obj` (dans `src/dataobject/docx_obj.py`) est la structure de transfert entre `office_service` et les consommateurs. Elle contient le nom du fichier, le nombre de pages, et les XML bruts (`document`, `styles`, `app`).

---

## Commandes de Développement

### Environnement virtuel

```powershell
# Activer l'environnement virtuel (Windows PowerShell)
.\.venv\Scripts\Activate.ps1

# Vérifier l'interpréteur actif
python -c "import sys; print(sys.executable)"

# Installer une nouvelle dépendance
pip install <package>
pip freeze > requirements.txt   # mettre à jour le fichier de dépendances
```

### Exécution

```powershell
# Lancer l'application depuis la racine du projet
python src/main.py
```

### Tests

```powershell
# Lancer tous les tests
python -m pytest test/ -v

# Lancer un répertoire de tests dédié à un module
python -m pytest test/uuid_service/ -v

# Lancer un fichier de test précis
python -m pytest test/test_uuid.py -v

# Filtrer par nom de test (substring match)
python -m pytest test/ -v -k "test_format"

# Couverture de code
python -m pytest test/ --cov=src --cov-report=term-missing

# Arrêter au premier échec
python -m pytest test/ -x
```

> `conftest.py` à la racine insère `src/` dans `sys.path` avant chaque session pytest.  
> Les imports dans les tests écrivent directement `from uuid_service import ...` sans préfixe `src.`.

### Débogage

```powershell
# Afficher les prints et logs pendant les tests (désactive la capture pytest)
python -m pytest test/ -v -s

# Voir le détail complet d'un échec
python -m pytest test/ -v --tb=long
```

---

## Directives de Code et Normes

### Créer un nouveau module dans `src/`

Chaque module est un sous-répertoire de `src/` avec cette structure systématique :

```
src/
└── <nom_module>/
    ├── __init__.py                  # Exports publics uniquement
    ├── <nom_module>_interface.py    # Contrat ABC — une seule classe abstraite
    └── <nom_module>_manager.py      # Implémentation concrète
```

#### `__init__.py` — n'exporter que l'interface et le manager principal

```python
# src/search_service/__init__.py
from .search_interface import SearchInterface
from .search_manager import SearchManager

__all__ = ["SearchInterface", "SearchManager"]
```

#### Fichier d'interface — contrat pur, aucune logique

S'inspirer de `graph_interface.py` : l'interface ne contient que des `@abstractmethod`, des annotations de type, et une docstring courte par méthode. Aucun attribut d'instance.

```python
# src/search_service/search_interface.py
from abc import ABC, abstractmethod


class SearchInterface(ABC):

    @abstractmethod
    def search(self, query: str) -> list[str]:
        """Retourne une liste de résultats correspondant à la requête."""
        ...

    @abstractmethod
    def index(self, documents: list[str]) -> None:
        """Indexe une liste de documents pour la recherche."""
        ...
```

#### Fichier manager — implémentation + méthodes privées séparées

S'inspirer de `graph_manager.py` : les helpers internes sont regroupés après un commentaire séparateur et préfixés `_`.

```python
# src/search_service/search_manager.py
from .search_interface import SearchInterface


class SearchManager(SearchInterface):

    def __init__(self) -> None:
        self._index: list[str] = []

    def index(self, documents: list[str]) -> None:
        self._index = list(documents)

    def search(self, query: str) -> list[str]:
        return [doc for doc in self._index if self._matches(doc, query)]

    # ------------------------------------------------------------------ helpers

    def _matches(self, document: str, query: str) -> bool:
        return query.lower() in document.lower()
```

#### Enregistrer le service dans `Main`

Ajouter la dépendance dans `src/main.py` en suivant le pattern existant :

```python
from search_service import SearchInterface, SearchManager

class Main:
    def __init__(self):
        ...
        self.search_service: SearchInterface = SearchManager()
```

### Créer les tests unitaires dans `test/`

Les tests d'un module vivent dans un sous-répertoire miroir de `test/`, avec la même organisation que `src/` :

```
test/
└── <nom_module>/
    ├── __init__.py          # Vide — requis pour la découverte pytest
    └── test_<nom_module>.py
```

#### Structure d'un fichier de test — modèle issu de `test/test_uuid.py`

```python
# test/search_service/test_search_manager.py
import pytest
from search_service import SearchManager


class TestSearchManager:
    """Suite de tests pour SearchManager."""

    @pytest.fixture
    def manager(self) -> SearchManager:
        """Instancie SearchManager avant chaque test."""
        return SearchManager()

    def test_search_returns_list(self, manager: SearchManager) -> None:
        manager.index(["Python is great", "Java is verbose"])
        result = manager.search("Python")
        assert isinstance(result, list)
        assert len(result) == 1

    def test_search_empty_index(self, manager: SearchManager) -> None:
        result = manager.search("anything")
        assert result == []

    def test_search_case_insensitive(self, manager: SearchManager) -> None:
        manager.index(["Hello World"])
        assert manager.search("hello") == ["Hello World"]
```

#### Règles pour les tests

- Regrouper les tests dans une classe `TestXxx` (pattern du projet, voir `TestUuidManager`).
- Une fixture par classe pour instancier l'objet sous test (`@pytest.fixture` en méthode de classe).
- Chaque méthode de test couvre **un seul comportement** (arrange / act / assert).
- Nommer les tests `test_<comportement_testé>` : lisible sans lire le corps.
- Tester via l'implémentation concrète — ne jamais instancier une ABC directement.
- Les imports utilisent directement le nom du module (`from search_service import ...`) sans préfixe `src.` grâce à `conftest.py`.

### Conventions générales

| Élément | Convention |
|---|---|
| Fichiers Python | `snake_case.py` |
| Classes | `PascalCase` |
| Méthodes / fonctions publiques | `snake_case` |
| Méthodes / attributs privés | `_snake_case` (préfixe `_`) |
| Constantes | `UPPER_SNAKE_CASE` |
| Interfaces (ABC) | Suffixe `Interface` ou préfixe `I` |
| Implémentations concrètes | Suffixe `Manager` |
| Classes de test | Préfixe `Test` + nom de la classe testée |
| Type hints | Obligatoires sur toutes les signatures publiques |
| Docstrings | Une ligne courte sur les méthodes d'interface uniquement |
| Commentaires inline | Uniquement si le *pourquoi* n'est pas évident |
| Séparateur helpers privés | `# ---- helpers` (tirets jusqu'à la colonne 70) |

### Ce qu'il ne faut pas faire

- Ne pas ajouter de logique dans `__init__.py` — exports uniquement.
- Ne pas importer les implémentations concrètes depuis `main.py` en les typant directement (`GraphManager` au lieu de `GraphInterface`) — toujours utiliser l'interface comme type déclaré.
- Ne pas sérialiser `np.ndarray` directement dans GraphML — les convertir en `str` CSV avant (voir `save_as_graphml` dans `GraphManager`).
- Ne pas appeler `initialize_model()` dans les tests unitaires de `module_embedding` — mocker le service ou utiliser une fixture légère isolée du modèle ONNX.

---

## Directives pour l'IHM (PyQt / PySide)

### Structure d'un module IHM dans `src/`

```
src/
└── module_ihm/
    ├── __init__.py
    ├── ihm_interface.py      # Contrat ABC de la fenêtre principale
    ├── main_window.py        # QMainWindow principale
    └── dialogs/              # Sous-répertoire pour les QDialog secondaires
        ├── __init__.py
        └── <nom>_dialog.py
```

```
test/
└── ihm/
    ├── __init__.py
    └── test_main_window.py   # Tests avec pytest-qt (qtbot)
```

---

### 1. Signaux et Slots — communication enfant → parent

**Règle :** utiliser `pyqtSignal` pour faire remonter les données d'une sous-fenêtre vers son parent. Ne jamais appeler directement une méthode du parent depuis l'enfant (`self.parent().do_something()` est interdit).

```python
# src/ihm/dialogs/load_dialog.py
from PyQt5.QtWidgets import QDialog, QFileDialog, QVBoxLayout, QPushButton
from PyQt5.QtCore import pyqtSignal


class LoadDialog(QDialog):

    # Signal émis avec le chemin du fichier choisi
    file_selected = pyqtSignal(str)

    def __init__(self, parent=None) -> None:
        super().__init__(parent)
        self._init_ui()

    def _init_ui(self) -> None:
        self.setWindowTitle("Charger un fichier DOCX")
        layout = QVBoxLayout(self)
        btn = QPushButton("Parcourir…")
        btn.clicked.connect(self._on_browse)
        layout.addWidget(btn)

    def _on_browse(self) -> None:
        path, _ = QFileDialog.getOpenFileName(self, "Ouvrir", "", "Word (*.docx)")
        if path:
            self.file_selected.emit(path)   # remonte le chemin au parent via signal
            self.accept()
```

```python
# src/ihm/main_window.py — connexion côté parent
class MainWindow(QMainWindow):

    def __init__(self) -> None:
        super().__init__()
        self._dialog: LoadDialog | None = None   # référence conservée (cf. règle 4)
        self._init_ui()

    def _on_open_dialog(self) -> None:
        self._dialog = LoadDialog(parent=self)
        self._dialog.file_selected.connect(self._on_file_selected)  # slot branché ici
        self._dialog.exec()

    def _on_file_selected(self, path: str) -> None:
        self._status_bar.showMessage(f"Fichier chargé : {path}")
```

---

### 2. `QDialog` vs `QWidget` / `QMainWindow`

| Cas d'usage | Classe à utiliser |
|---|---|
| Formulaire de configuration, boîte de dialogue éphémère | `QDialog` |
| Fenêtre secondaire complexe avec cycle de vie propre | `QWidget` |
| Fenêtre principale de l'application | `QMainWindow` |

```python
# Bon usage — QDialog pour un formulaire de paramètres
class SettingsDialog(QDialog):
    settings_saved = pyqtSignal(dict)
    ...

# Bon usage — QWidget pour un panneau de résultats indépendant
class ResultPanel(QWidget):
    ...

# Mauvais usage — QMainWindow pour une boîte de dialogue
class ConfirmDialog(QMainWindow):   # trop lourd, utiliser QDialog
    ...
```

---

### 3. Toujours typer les signaux

Déclarer le type du signal explicitement pour éviter les erreurs silencieuses à l'exécution.

```python
# Correct
file_selected = pyqtSignal(str)
analysis_done = pyqtSignal(dict)
progress_updated = pyqtSignal(int)
graph_ready = pyqtSignal(object)    # np.ndarray ou nx.Graph

# Incorrect — signal non typé, accepte n'importe quoi sans vérification
file_selected = pyqtSignal()
```

Pour les signaux transportant plusieurs valeurs, utiliser un `dict` ou une dataclass plutôt qu'un signal multi-arguments :

```python
# Préférer
result_ready = pyqtSignal(dict)        # {"tokens": [...], "score": 0.87}

# Éviter quand le nombre d'arguments dépasse 2
result_ready = pyqtSignal(list, float, str)
```

---

### 4. Conserver les références des sous-fenêtres (anti-GC)

Python détruit les objets Qt sans référence forte dès que la méthode qui les crée se termine. Toujours stocker les fenêtres ouvertes dans un attribut de la classe parente.

```python
# Incorrect — la fenêtre est détruite à la sortie de _open_panel()
def _open_panel(self) -> None:
    panel = ResultPanel()
    panel.show()   # détruite immédiatement après cette ligne

# Correct — référence conservée dans self
def _open_panel(self) -> None:
    self._result_panel = ResultPanel()
    self._result_panel.show()
```

Pour plusieurs sous-fenêtres de même type, utiliser une liste :

```python
self._open_panels: list[ResultPanel] = []

def _open_panel(self) -> None:
    panel = ResultPanel()
    panel.destroyed.connect(lambda: self._open_panels.remove(panel))
    self._open_panels.append(panel)
    panel.show()
```

---

### 5. Séparer layout et logique — `_init_ui()`

Toute la création graphique (widgets, layouts, styles) est encapsulée dans `_init_ui()`, appelée une seule fois depuis `__init__`. La logique métier reste dans des méthodes séparées.

```python
class MainWindow(QMainWindow):

    def __init__(self) -> None:
        super().__init__()
        self._service: GraphInterface = GraphManager()   # logique métier
        self._init_ui()                                  # rendu graphique

    # ------------------------------------------------------------------ ui

    def _init_ui(self) -> None:
        self.setWindowTitle("Solon — Analyse sémantique")
        self.resize(1200, 800)

        central = QWidget()
        self.setCentralWidget(central)
        layout = QVBoxLayout(central)

        self._btn_load = QPushButton("Charger un fichier DOCX")
        self._btn_load.clicked.connect(self._on_load)
        layout.addWidget(self._btn_load)

        self._status_bar = self.statusBar()

    # ------------------------------------------------------------------ slots

    def _on_load(self) -> None:
        self._dialog = LoadDialog(parent=self)
        self._dialog.file_selected.connect(self._on_file_selected)
        self._dialog.exec()

    def _on_file_selected(self, path: str) -> None:
        self._status_bar.showMessage(f"Analyse de : {path}")
```

---

### Tests IHM avec `pytest-qt`

Installer `pytest-qt` :

```powershell
pip install pytest-qt
```

Utiliser la fixture `qtbot` fournie par `pytest-qt` pour gérer le cycle de vie des widgets dans les tests :

```python
# test/ihm/test_main_window.py
import pytest
from pytestqt.qtbot import QtBot
from ihm import MainWindow


class TestMainWindow:

    @pytest.fixture
    def window(self, qtbot: QtBot) -> MainWindow:
        win = MainWindow()
        qtbot.addWidget(win)   # pytest-qt gère la destruction après le test
        return win

    def test_window_title(self, window: MainWindow) -> None:
        assert "Solon" in window.windowTitle()

    def test_load_button_exists(self, window: MainWindow) -> None:
        assert window._btn_load is not None
        assert window._btn_load.isEnabled()

    def test_file_selected_signal(self, window: MainWindow, qtbot: QtBot) -> None:
        from ihm.dialogs.load_dialog import LoadDialog
        dialog = LoadDialog()
        qtbot.addWidget(dialog)

        with qtbot.waitSignal(dialog.file_selected, timeout=500) as blocker:
            dialog.file_selected.emit("/tmp/test.docx")

        assert blocker.args == ["/tmp/test.docx"]
```

**Règles spécifiques aux tests IHM :**
- Toujours passer les widgets à `qtbot.addWidget()` — assure leur nettoyage après chaque test.
- Tester les signaux avec `qtbot.waitSignal()`, jamais en appelant directement les slots.
- Ne pas afficher de fenêtre (`win.show()`) dans les tests sauf si strictement nécessaire.
- Une `QApplication` est créée automatiquement par `pytest-qt` — ne pas en instancier une manuellement dans les fixtures.
