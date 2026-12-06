<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:9333EA,100:EC4899&height=250&section=header&text=AVL%20Tree%20Studio&fontSize=55&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Interactive%20Self-Balancing%20Binary%20Search%20Tree%20Visualizer&descAlignY=60&descSize=16"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=EC4899&center=true&vCenter=true&width=650&lines=Visualize.+Rotate.+Balance.;Master+AVL+Trees+Interactively;Explore+LL+RR+LR+RL+Rotations;Turning+Algorithms+into+Visual+Experiences" alt="Typing Animation"/>

<br>

![HTML](https://img.shields.io/badge/HTML5-2563EB?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-EC4899?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-9333EA?style=for-the-badge&logo=javascript&logoColor=white)
![DSA](https://img.shields.io/badge/Data_Structures-2563EB?style=for-the-badge)
![AVL](https://img.shields.io/badge/AVL_Algorithm-EC4899?style=for-the-badge)

<br>

**Visualize. Rotate. Balance.**

*Making complex algorithms easier through interactive visualization.*

<br>

<a href="https://nishkha-ansi.github.io/AVL-Tree-Visualizer/">
<img src="https://img.shields.io/badge/EXPLORE_LIVE_DEMO-EC4899?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"/>
</a>

<a href="https://github.com/nishkha-ansi/AVL-Tree-Visualizer">
<img src="https://img.shields.io/badge/SOURCE_CODE-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Source Code"/>
</a>

</div>

---

## 🌐 Overview

AVL Tree Studio is an interactive web-based educational
application designed to simplify the understanding of
self-balancing Binary Search Trees.

The application implements AVL tree algorithms and
provides interactive visualization of insertion,
deletion, searching, balance factors and rotations.

It combines Data Structures and Algorithms with
modern web development to create an engaging
visual learning experience.

🔗 **Live Application:**  
https://nishkha-ansi.github.io/AVL-Tree-Visualizer/

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🌳 Live AVL Visualization | Interactive tree representation |
| ➕ Insertion | Insert nodes with automatic rebalancing |
| 🗑️ Deletion | Delete nodes while maintaining AVL balance |
| 🔍 Searching | Animated search path visualization |
| 🔄 LL Rotation | Single right rotation demonstration |
| 🔄 RR Rotation | Single left rotation demonstration |
| 🔄 LR Rotation | Left-right double rotation |
| 🔄 RL Rotation | Right-left double rotation |
| ⚖️ Balance Analyzer | Inspect individual node balance factors |
| 📊 Tree Statistics | Nodes, height, root, minimum and maximum |
| 🎲 Random Tree | Generate random AVL trees |
| 🏗️ Build AVL | Construct a tree using multiple values |
| 📚 Example Trees | Load predefined rotation examples |
| 🔄 Traversals | Inorder, preorder and postorder |
| 📜 Operation History | Track performed operations |
| 🌙 Theme Switching | Light and dark modes |
| ⏱️ Complexity Analysis | Understand AVL algorithm efficiency |
| 🎯 Reference Demo | Explore a separate reference tree structure |

---

## 🧠 What is an AVL Tree?

An AVL Tree is a self-balancing Binary Search Tree
in which the height difference between the left
and right subtrees of every node is at most one.

After insertion or deletion, the tree performs
rotations whenever necessary to maintain balance.

### Balanced AVL Tree

```mermaid
graph TD
    A((40)) --> B((20))
    A --> C((60))
    B --> D((10))
    B --> E((30))
    C --> F((50))
    C --> G((70))

    classDef root fill:#9333ea,stroke:#9333ea,color:#ffffff
    classDef left fill:#2563eb,stroke:#2563eb,color:#ffffff
    classDef right fill:#ec4899,stroke:#ec4899,color:#ffffff

    class A root
    class B,D,E left
    class C,F,G right
```

---

## ⚖️ Balance Factor

The Balance Factor determines whether a node
is balanced or requires rotation.

**Balance Factor = Height of Left Subtree - Height of Right Subtree**

| Balance Factor | Meaning |
| :---: | :--- |
| -2 or less | Right-heavy imbalance |
| -1 | Right-heavy but balanced |
| 0 | Perfectly balanced at this node |
| +1 | Left-heavy but balanced |
| +2 or more | Left-heavy imbalance |

Every node in a valid AVL Tree must have
a balance factor of -1, 0 or +1.

---

## 🔄 The Four AVL Rotations

### 1. LL Rotation — Left-Left Case

Occurs when a node becomes unbalanced due to
an insertion into the left subtree of its left child.

**Solution:** Single right rotation.

**Example insertion:** 30, 20, 10

```mermaid
graph LR
    subgraph Before
        A((30)) --> B((20))
        B --> C((10))
    end

    subgraph After
        D((20)) --> E((10))
        D --> F((30))
    end

    A -. Right Rotation .-> D

    classDef pink fill:#ec4899,stroke:#ec4899,color:#ffffff
    classDef blue fill:#2563eb,stroke:#2563eb,color:#ffffff

    class A,B,C pink
    class D,E,F blue
```

### 2. RR Rotation — Right-Right Case

Occurs when a node becomes unbalanced due to
an insertion into the right subtree of its right child.

**Solution:** Single left rotation.

**Example insertion:** 10, 20, 30

```mermaid
graph LR
    subgraph Before
        A((10)) --> B((20))
        B --> C((30))
    end

    subgraph After
        D((20)) --> E((10))
        D --> F((30))
    end

    A -. Left Rotation .-> D

    classDef pink fill:#ec4899,stroke:#ec4899,color:#ffffff
    classDef blue fill:#2563eb,stroke:#2563eb,color:#ffffff

    class A,B,C pink
    class D,E,F blue
```

### 3. LR Rotation — Left-Right Case

Occurs when the left subtree becomes heavy
on its right side.

**Solution:**

1. Left rotation on the left child.
2. Right rotation on the unbalanced node.

**Example insertion:** 30, 10, 20

### 4. RL Rotation — Right-Left Case

Occurs when the right subtree becomes heavy
on its left side.

**Solution:**

1. Right rotation on the right child.
2. Left rotation on the unbalanced node.

**Example insertion:** 10, 30, 20

### Rotation Summary

| Case | Example Input | Required Rotation |
| :---: | :---: | :--- |
| LL | 30, 20, 10 | Right Rotation |
| RR | 10, 20, 30 | Left Rotation |
| LR | 30, 10, 20 | Left + Right Rotation |
| RL | 10, 30, 20 | Right + Left Rotation |

---

## 🔬 Application Workflow

```mermaid
graph TD
    A[User Input] --> B[Select Operation]
    B --> C[Insert or Delete]
    B --> D[Search]
    C --> E[Update Node Heights]
    E --> F[Calculate Balance Factor]
    F --> G{Balanced}
    G -->|Yes| H[Render AVL Tree]
    G -->|No| I[Identify Rotation]
    I --> J[Perform Rotation]
    J --> H
    D --> H
    H --> K[Tree Statistics]
    H --> L[Traversal Results]
    H --> M[Operation History]

    classDef blue fill:#2563eb,stroke:#2563eb,color:#ffffff
    classDef pink fill:#ec4899,stroke:#ec4899,color:#ffffff
    classDef purple fill:#9333ea,stroke:#9333ea,color:#ffffff

    class A,E,F blue
    class C,D,I,J,K,L,M pink
    class B,G,H purple
```

---

## 🔄 Tree Traversals

For the following AVL Tree:

```text
              40
            /    \
          20      60
         /  \    /  \
       10   30  50   70
```

| Traversal | Order | Result |
| :--- | :--- | :--- |
| Inorder | Left - Root - Right | 10, 20, 30, 40, 50, 60, 70 |
| Preorder | Root - Left - Right | 40, 20, 10, 30, 60, 50, 70 |
| Postorder | Left - Right - Root | 10, 30, 20, 50, 70, 60, 40 |

Inorder traversal returns the values in sorted order.

---

## ⚙️ Core Algorithms

The application implements the following
JavaScript functions:

| Function | Purpose |
| :--- | :--- |
| getHeight() | Retrieve the height of a node |
| updateHeight() | Update node height |
| getBalance() | Calculate balance factor |
| rotateLeft() | Perform left rotation |
| rotateRight() | Perform right rotation |
| insertAVL() | Insert and rebalance the tree |
| deleteAVL() | Delete and rebalance the tree |
| getMinNode() | Locate the minimum node |
| inorder() | Perform inorder traversal |
| preorder() | Perform preorder traversal |
| postorder() | Perform postorder traversal |
| renderTree() | Render the tree visualization |
| updateBalanceTable() | Update balance factor analysis |
| renderHistory() | Display operation history |

---

## ⏱️ Time Complexity

| Operation | Average Case | Worst Case |
| :--- | :---: | :---: |
| Searching | O(log n) | O(log n) |
| Insertion | O(log n) | O(log n) |
| Deletion | O(log n) | O(log n) |
| Single Rotation | O(1) | O(1) |
| Double Rotation | O(1) | O(1) |
| Inorder Traversal | O(n) | O(n) |
| Preorder Traversal | O(n) | O(n) |
| Postorder Traversal | O(n) | O(n) |

AVL Trees maintain logarithmic height through
automatic rebalancing.

These complexities describe the underlying AVL
algorithms, excluding visualization and animation
overheads.

---

## 📊 BST vs AVL Tree

| Feature | Binary Search Tree | AVL Tree |
| :--- | :--- | :--- |
| Self-balancing | No | Yes |
| Rotations | Not required | Required |
| Average Search | O(log n) | O(log n) |
| Worst-case Search | O(n) | O(log n) |
| Worst-case Insertion | O(n) | O(log n) |
| Worst-case Deletion | O(n) | O(log n) |
| Balance Factor | Not required | Required |
| Implementation | Simpler | More complex |
| Tree Height | May become skewed | O(log n) |

---

## 💻 Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=html,css,js,vscode,git,github&theme=dark"/>

</div>

| Technology | Purpose |
| :--- | :--- |
| HTML5 | Application structure |
| CSS3 | Responsive design and animations |
| JavaScript | AVL algorithms and interactions |
| SVG | Tree connections and rotation visualization |
| VS Code | Development environment |
| GitHub | Source code management |
| GitHub Pages | Website deployment |

---

## 📂 Project Structure

```text
AVL-Tree-Visualizer/
│
├── index.html
└── README.md
```

The application uses a single-file architecture
containing HTML, CSS and JavaScript.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/nishkha-ansi/AVL-Tree-Visualizer.git
```

### 2. Navigate to the project folder

```bash
cd AVL-Tree-Visualizer
```

### 3. Run the application

Open `index.html` in your web browser.

No additional libraries or installation are required.

### 4. Try the online version

<div align="center">

<a href="https://nishkha-ansi.github.io/AVL-Tree-Visualizer/">
<img src="https://img.shields.io/badge/LAUNCH_AVL_TREE_STUDIO-EC4899?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>

</div>

---

## 🎯 Learning Objectives

- Understand self-balancing Binary Search Trees.
- Learn AVL insertion and deletion algorithms.
- Explore LL, RR, LR and RL rotations.
- Understand balance factor calculations.
- Analyze algorithm time complexity.
- Strengthen recursive problem-solving skills.
- Connect theoretical DSA with practical implementation.
- Learn through interactive algorithm visualization.

---

## 📌 Reference Demonstration

The application includes a separate reference
structure for the values:

10, 20, 30, 40, 50

This demonstration is intentionally separate
from the standard sequential AVL insertion algorithm.

It should not be interpreted as the guaranteed output
of sequential AVL insertion.

---

## 🔮 Future Enhancements

- Interactive DSA practice quizzes.
- Additional tree data structure visualizations.
- Adjustable animation speed.
- Export tree diagrams.
- Side-by-side BST and AVL comparison.
- Algorithm performance comparison.
- Expanded educational demonstrations.

---

## 🌳 Related Project

<div align="center">

### Binary Search Tree Studio

*Interactive Binary Search Tree Visualizer*

Explore BST insertion, deletion, searching,
tree traversals and complexity analysis.

<br>

<a href="https://nishkha-ansi.github.io/Binary-Search-Tree/">
<img src="https://img.shields.io/badge/BST_LIVE_DEMO-EC4899?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>

<a href="https://github.com/nishkha-ansi/Binary-Search-Tree">
<img src="https://img.shields.io/badge/BST_SOURCE_CODE-2563EB?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</div>

---

## 👩‍💻 Developer

<div align="center">

### Nishkha Ansi P

**B.Tech Computer Science and Engineering**

Artificial Intelligence & Machine Learning

SRM Institute of Science and Technology

<br>

<a href="https://github.com/nishkha-ansi">
<img src="https://img.shields.io/badge/GitHub-2563EB?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://www.linkedin.com/in/nishkha-ansi/">
<img src="https://img.shields.io/badge/LinkedIn-9333EA?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="mailto:nishkhaansip@gmail.com">
<img src="https://img.shields.io/badge/Email-EC4899?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<a href="https://nishkha-ansi.github.io/nishkha-ansi-personal-website/">
<img src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>

<br><br>

### Creating. Learning. Growing.

*Turning classroom concepts into interactive digital experiences.*

<br>

⭐ Star this repository if you find it helpful!

<br><br>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,50:9333EA,100:EC4899&height=130&section=footer"/>

</div>
