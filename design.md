# Gloommy Design Document

## 1. System Overview

**Gloommy** is a "Pinterest for your AI" application that implements the **Cross-modal RAG (Retrieval-Augmented Generation)** framework. It bridges the gap between retrieval and generation by decomposing complex user prompts into sub-dimensional components and using **Pareto-Optimal retrieval** to ground generative AI models (Google Gemini 2.5) in specific visual contexts.

The system addresses scenarios where no single image captures an entire query by breaking down prompts and images into sub-dimensions (e.g., style, object, composition) to retrieve a complementary set of assets.

## 2. Architecture

The application follows a client-server architecture:

- **Frontend**: A responsive Single Page Application (SPA) built with React.
- **Backend**: A RESTful API built with FastAPI that handles ML inference, vector search, and image generation.
- **Data Storage**:
  - **Vector Database**: Custom in-memory vector store with persistence (`pickle`) for fast retrieval.
  - **File System**: Storage for uploaded and processed images.

![Architecture Diagram](screenshots/architecture.png)

## 3. Core Components

### 3.1 Backend (`/backend`)

- **API Layer (`main.py`)**:
  - Handles HTTP requests from the frontend.
  - Manages global instances of `RAGEngine` and `VectorDB`.
  - Endpoints for ingestion (zip/url), generation, and gallery viewing.

- **RAG Engine (`core/rag.py`)**:
  - **Sub-Dimensional Decomposition**: Uses **SpaCy** to break down prompts into granular sub-queries (lemmas/keywords).
  - **Hybrid Retrieval**: Combines sparse keyword matching with dense semantic alignment using CLIP and a custom `VisionAdapter`.
  - **Pareto Frontier Selection**: Selects a Pareto-optimal set of images to optimize the trade-off between lexical accuracy and visual-semantic similarity.
  - **Generation**: Interfaces with **Google Gemini 2.5 Flash** to generate images based on the retrieved context.

- **Vector Database (`core/vector_db.py`)**:
  - Manages the storage and retrieval of image embeddings and metadata.
  - Supports persistence via `pickle`.

### 3.2 Frontend (`/frontend`)

- **Framework**: React with Vite build tool.
- **Styling**: Tailwind CSS for utility-first styling.
- **UI Components**: Shadcn UI for consistent and accessible components.
- **Icons**: Lucide React.
- **Layout**: `react-masonry-css` for the "Pinterest-like" grid layout.

## 4. Workflows

### 4.1 Data Ingestion

1.  **User Action**: Uploads a ZIP file containing images and `metadata.json`, or provides an image URL.
2.  **Processing**:
    - Images are saved to disk.
    - CLIP embeddings are computed.
    - Metadata (captions) is processed.
3.  **Indexing**: Data is added to the in-memory Vector DB and persisted.

### 4.2 Image Generation (RAG Pipeline)

1.  **User Action**: Enters a text prompt.
2.  **Decomposition**: System decomposes the prompt into sub-queries using SpaCy.
3.  **Retrieval**:
    - **Sparse Search**: Keyword matching against image captions.
    - **Dense Search**: Semantic similarity using CLIP embeddings via `VisionAdapter`.
4.  **Selection**: The Pareto Frontier algorithm selects a set of images that best cover the distinct aspects of the prompt.
5.  **Generation**: The selected images and the original prompt are sent to Google Gemini 2.5 Flash to generate a new image.
6.  **Response**: The generated image and the retrieved context (images used) are returned to the user.

## 5. Directory Structure

```
/
├── backend/
│   ├── core/           # ML and Business Logic
│   │   ├── rag.py
│   │   ├── vector_db.py
│   │   ├── models.py
│   │   └── config.py
│   ├── data/           # Data storage (ignored in git)
│   ├── main.py         # FastAPI Entrypoint
│   └── requirements.txt
├── frontend/
│   ├── src/            # React Source
│   ├── public/         # Static assets
│   ├── index.html
│   └── vite.config.ts
├── screenshots/        # Documentation images
└── README.md
```

## 6. Key Algorithms & Models

- **Embedding Model**: `openai/clip-vit-base-patch32`
- **NLP Model**: `en_core_web_sm` (SpaCy)
- **Generative Model**: Google Gemini 2.5 Flash
- **Retrieval Algorithm**: Multi-objective Pareto optimization (lexical vs. semantic).
