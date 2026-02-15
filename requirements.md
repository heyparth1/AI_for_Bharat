# Gloommy Requirements

## 1. System Requirements

- **Operating System**: Linux (developed and tested on), Windows, or macOS.
- **Hardware**:
  - **GPU**: NVIDIA GPU with CUDA support is highly recommended for CLIP inference and faster processing.
  - **RAM**: Sufficient memory to hold the Vector DB and run the ML models (8GB+ recommended).

## 2. Infrastructure & Environment

- **Python**: Version 3.10 or higher.
- **Node.js**: LTS version (v18+ recommended) for frontend tooling.
- **Package Managers**: `pip` (Python), `npm` (Node.js).

## 3. External Services

- **Google Gemini API**: A valid API key is required to access the Gemini 2.5 Flash model for image generation.
  - Environment Variable: `GEMINI_API_KEY` (or passed via API request).
- **Hugging Face Hub**: Access to download the `openai/clip-vit-base-patch32` model (automatic).

## 4. Backend Dependencies (`backend/requirements.txt`)

- **Framework**:
  - `fastapi`: Web framework for building APIs.
  - `uvicorn`: ASGI server.
  - `python-multipart`: For file upload support.
- **Machine Learning & AI**:
  - `torch`: PyTorch deep learning framework.
  - `transformers`: Hugging Face transformers for CLIP.
  - `google-genai`: SDK for Google's Gemini models.
  - `spacy`: NLP library for prompt decomposition.
  - `pillow`: Image processing library.
  - `numpy`: Numerical computing.
- **Utilities**:
  - `requests`: For handling external HTTP requests (e.g., URL ingestion).

**Model Downloads Required:**

- `python -m spacy download en_core_web_sm`

## 5. Frontend Dependencies (`frontend/package.json`)

- **Core**:
  - `react`: UI library.
  - `react-dom`: React DOM renderer.
  - `vite`: Build tool and development server.
  - `typescript`: Static typing (dev dependency).
- **Styling & UI**:
  - `tailwindcss`: Utility-first CSS framework.
  - `postcss`: CSS tool.
  - `autoprefixer`: CSS vendor prefixer.
  - `clsx`, `tailwind-merge`: Class name utilities.
  - `lucide-react`: Icon set.
  - `react-masonry-css`: Masonry layout for the gallery.
  - _Shadcn UI components_ (installed as code, relying on `radix-ui` primitives).

## 6. Functional Requirements

### 6.1 User Interface

- **Gallery View**: Display a grid of existing assets (images).
- **Upload Interface**: Allow users to drag-and-drop ZIP files or enter URLs for image ingestion.
- **Generation Interface**: Input field for text prompts and a display area for the generated result and retrieved context.

### 6.2 Data Ingestion

- **ZIP Upload**: Support unpacking ZIPs containing images and a `metadata.json` file.
- **URL Ingestion**: Download and process images from a direct URL.
- **Metadata Processing**: extracting filenames and captions for indexing.

### 6.3 Search & Retrieval

- **Decomposition**: Accurately break down complex prompts into sub-components.
- **Hybrid Search**: Perform both sparse (keyword) and dense (vector) properties.
- **Pareto Selection**: Return a diverse set of images that satisfy different aspects of the query.

### 6.4 Generation

- **Context Integration**: Pass retrieved image context effectively to the GenAI model.
- **Image Synthesis**: Generate high-quality images adhering to the prompt and context.

## 7. Non-Functional Requirements

- **Performance**: Retrieval should be sub-second for a reasonable database size. Generation time depends on the external API.
- **Usability**: The UI should be intuitive and responsive.
- **Maintainability**: Code should be modular (separation of concerns between decomposition, retrieval, and generation).
