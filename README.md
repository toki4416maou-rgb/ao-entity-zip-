# Ao: Unified Cognitive Architecture Engine

## 🇺🇸 English Version

### Overview
Ao is an experimental, AGI-inspired cognitive architecture built entirely from scratch in vanilla JavaScript and WebGL2. Running completely client-side in the browser, it simulates complex human-like cognitive processes without relying on heavy external deep learning frameworks (like PyTorch or TensorFlow).

### Core Philosophies
*   **Pure Symbolic AI Approach:** A hardcore traditional symbolic architecture that merges classical heuristic/statistical computer vision with purely symbolic causal reasoning and concept graphs, completely bypassing neural networks.
*   **Disentangled Representation:** Instead of memorizing raw pixels (like standard neural networks), the system disentangles multi-modal data into independent cognitive layers (Color, Luminance, Spatial Geometry, and Texture). Each layer maintains its own Bayesian confidence score.
*   **Extreme Optimization:** Engineered to run autonomously within a constrained 8GB RAM environment using Structure of Arrays (SoA) memory layouts, Web Workers, and WebGL compute shaders.

### Key Technical Features

**1. Sensory & Perception Pipeline (WebGL2 Compute)**
*   Custom WebGL2 shaders for high-speed feature extraction (HOG, Gabor, LBP) directly in the browser.
*   Real-time vanishing point estimation using RANSAC and predictive coding for spatial geometry reconstruction.

**2. Cognitive & Causal Reasoning**
*   **Causal Intervention Reasoner (CIR):** Dynamically forms causal chains and hierarchical concept graphs (`is-a`, `has-property`) to understand relationships between objects and events.
*   **Hippocampal Replay & Memory:** Implements episodic memory consolidation, importance sorting, and temporal decay functions. Heavy sorting and JSON compression are aggressively offloaded to Web Workers to prevent UI blocking.

**3. Generative Synthesis & Multi-modality**
*   **Concept Synthesizer:** Capable of generating unseen visual concepts by mathematically combining disentangled abstract vectors (e.g., shape, color, body trajectory), avoiding the need for massive pre-trained diffusion models.
*   **Autonomous Language Engine:** Uses a custom statistical tokenizer and n-gram frequencies integrated with the CIR's logic to generate structural natural language responses autonomously.

**4. Systems Engineering & Performance**
*   **High-Performance Memory:** Utilizes IndexedDB with raw `Float32Array` SoA (Structure of Arrays) for massive, optimized vector storage and retrieval.
*   **Event-Loop Optimization:** Features a custom scheduler utilizing `requestAnimationFrame` batching, Idle Garbage Collection (IdleGC), and off-main-thread computation.

---

## 🇯🇵 日本語版 (Japanese Version)

### 概要 (Overview)
「Ao」は、外部の重いディープラーニングフレームワーク（PyTorchやTensorFlowなど）に一切依存せず、Pure JavaScriptとWebGL2のみでフルスクラッチ構築されたAGI（汎用人工知能）志向の認知アーキテクチャです。ブラウザ上で完全にローカル動作し、人間の脳に似た複雑な認知プロセスをシミュレートします。

### コアコンセプト (Core Philosophies)
*   **純粋なシンボリックAI（Pure Symbolic AI）:** ニューラルネットワークを一切使わず、古典的でヒューリスティックなコンピュータビジョンと、純粋な記号的因果推論・概念グラフを極限まで作り込んだ、旧来のガチシンボリックアーキテクチャです。
*   **解離型表現 (Disentangled Representation):** 生のピクセルを丸暗記するのではなく、視覚データを「色相」「明度」「空間幾何」「テクスチャ」などの独立した認知レイヤーに分解（解離）して記憶します。各レイヤーは独自のベイズ的信用値（Confidence Score）を持ちます。
*   **極限の最適化 (Extreme Optimization):** メモリ8GB程度の制約された環境下でも自律稼働できるように設計されています。SoA（Structure of Arrays）メモリレイアウト、Web Worker、WebGLコンピュートシェーダーを駆使しています。

### 主要な技術機能 (Key Technical Features)

**1. 感覚・知覚パイプライン (WebGL2 Compute)**
*   HOG、Gabor、LBPなどの特徴抽出をブラウザ上で超高速に行うための独自のWebGL2シェーダーを実装。
*   RANSACを用いたリアルタイムの消失点推定と、予測符号化（Predictive Coding）による空間幾何学の再構築。

**2. 認知・因果推論 (Cognitive & Causal Reasoning)**
*   **因果推論野 (CIR):** 因果の連鎖や階層的な概念グラフ（`is-a`, `has-property`）を動的に形成し、事象や物体の関係性を論理的に理解します。
*   **海馬リプレイとエピソード記憶:** エピソード記憶の定着、重要度ベースのソート、時間経過による忘却機能（Temporal Decay）を実装。メインスレッドをブロックしないよう、重い計算や圧縮処理はすべてWeb Workerにオフロードされています。

**3. 生成合成とマルチモーダル (Generative Synthesis & Multi-modality)**
*   **概念合成エンジン (Concept Synthesizer):** 巨大なDiffusionモデルに頼ることなく、形状、色、経路などの抽象化されたベクトルを数学的に結合することで、未知の視覚概念をゼロから生成する能力を持ちます。
*   **自律言語エンジン (Autonomous Language Engine):** 独自の統計的トークナイザーとN-gram頻度解析を因果推論ロジックと統合し、自然言語のテキスト応答を自律的に構造化・生成します。

**4. システムエンジニアリングとパフォーマンス (Systems Engineering)**
*   **高性能メモリ管理:** `Float32Array`のSoA（配列の構造体）形式とIndexedDBを活用し、巨大なベクトルデータの保存・読み出しを極限まで最適化。
*   **イベントループ最適化:** `requestAnimationFrame`を用いたバッチ処理、アイドル時のガベージコレクション（IdleGC）、マルチスレッド化を組み合わせたカスタムスケジューラを実装し、60fpsのレンダリングを維持します。
