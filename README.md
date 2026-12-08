FaceCluster – AI-Powered Face Recognition & Automatic Photo Grouping
FaceCluster is a full-stack computer vision application that detects faces in a photo collection, converts each detected face into a numerical embedding, and groups likely matches into person-wise photo collections.

The project is inspired by the People grouping experience in photo-gallery applications. It is designed as an academic/research project using a labelled dataset, pretrained face embeddings, and unsupervised clustering.
Current status: Architecture and Phase 1 plan defined. Update this README as implementation, experiments, and evaluation are completed. Do not describe planned functionality as already implemented.

Table of contents
- 1. Project objective
- 2. Key features
- 3. System architecture
- 4. Technology stack
- 5. Dataset
- 6. Face grouping pipeline
- 7. Repository structure
- 8. Getting started
- 9. Phase-wise implementation plan
- 10. Evaluation strategy
- 11. API plan
- 12. Privacy and responsible use
- 13. Future enhancements
- 14. License
1. Project objective
Photo collections often contain multiple images of the same people captured under different lighting conditions, poses, expressions, backgrounds, and camera angles. Manually organizing these photographs is time-consuming.

FaceCluster aims to automate photo organization by:
1. Detecting faces in photographs.
2. Aligning and preprocessing detected faces.
3. Extracting facial feature embeddings using a deep learning model.
4. Measuring similarity between face embeddings.
5. Clustering likely matches into anonymous person groups.
6. Presenting the resulting groups in a searchable photo gallery.
7. Allowing users to review and correct incorrect group assignments.
The system initially labels groups as Person 1, Person 2, etc. It does not need to determine a person's real-world name.
2. Key features
Planned core features
- Batch image upload: Process a folder or collection of photographs.
- Face detection: Locate one or more faces in each image.
- Face alignment: Use facial landmarks to normalize face crops.
- Embedding extraction: Generate a feature vector for each detected face.
- Similarity matching: Compare embeddings using cosine similarity or a distance metric.
- Automatic clustering: Group likely matches using DBSCAN or HDBSCAN.
- Person-wise gallery: Display photographs grouped by anonymous person labels.
- Manual correction: Let users review, merge, split, rename, or reassign groups.
- Unassigned faces: Keep uncertain faces separate instead of forcing them into a group.
3. System architecture
```mermaid
flowchart TD
    A[React Photo Gallery] --> B[FastAPI Backend]
    B --> C[Image Upload and Validation]
    C --> D[Image Preprocessing]
    D --> E[RetinaFace Detection]
    E --> F[Face Alignment and Cropping]
    F --> G[ArcFace Embedding Extraction]
    G --> H[Embedding Storage]
    H --> I[Similarity Calculation]
    I --> J[DBSCAN / HDBSCAN Clustering]
    J --> K[Person-wise Groups]
    K --> L[User Review and Corrections]
    L --> A
    B --> M[(PostgreSQL Metadata)]
    B --> N[(Image Storage)]
```
Architecture components
Component	Responsibility
React frontend	Upload images, display groups, and support user review
FastAPI backend	Expose APIs and coordinate processing jobs
Image preprocessing	Validate, orient, and prepare input images
RetinaFace	Detect faces and facial landmarks
ArcFace	Generate identity-discriminative face embeddings
Similarity module	Calculate cosine similarity or embedding distance
DBSCAN / HDBSCAN	Cluster similar face embeddings
PostgreSQL	Store image records, face metadata, groups, and corrections
Image storage	Store original photographs and derived face crops securely


See [ARCHITECTURE_FLOW.md](ARCHITECTURE_FLOW.md) for a more detailed workflow.
4. Technology stack
Layer	Technology	Purpose
Programming language	Python	AI pipeline and backend
Deep learning	PyTorch	Model inference and optional fine-tuning
Face detection	RetinaFace	Face localization and landmarks
Face recognition embeddings	ArcFace	Facial feature extraction
Clustering	scikit-learn DBSCAN / HDBSCAN	Automatic face grouping
Numerical processing	NumPy	Embedding and similarity operations
Image processing	OpenCV, Pillow	Image loading, alignment, and cropping
Backend	FastAPI	REST API
Frontend	React + TypeScript	Interactive photo gallery
Database	PostgreSQL	Application metadata
Optional vector search	pgvector	Similarity search over stored embeddings


Model choice, package versions, pretrained-weight source, and license terms should be recorded in the implementation.
5. Dataset
Initial dataset recommendation: CelebA
The initial experiment is planned around a subset of the CelebA (CelebFaces Attributes Dataset), subject to its terms of use and the project's permitted research purpose.

Dataset information:
- 202,599 aligned face images.
- 10,177 identities.
- Identity annotations and facial attribute annotations.
- Useful for identity-labelled experiments and preprocessing practice.
Official dataset page: https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html

Check the dataset's current access conditions, license, and usage restrictions before downloading or redistributing it.
Dataset organization
For the project pipeline, identity annotations can be converted into this folder layout:
dataset/
├── raw/
│   ├── person_001/
│   │   ├── image_001.jpg
│   │   └── image_002.jpg
│   ├── person_002/
│   │   ├── image_001.jpg
│   │   └── image_002.jpg
│   └── ...
│
├── processed/
│   └── dataset_manifest.csv
│
├── train/
├── validation/
└── test/
The folder names are anonymous dataset identity labels, not real-world names.
Initial target
The first working subset will target approximately 10,000–15,000 images, with multiple images per identity. The final number of images and identities will depend on dataset quality, identity distribution, storage, and compute resources.
Dataset split
For a generalization experiment, split by identity rather than randomly splitting individual images:
- Training: 70% of identities.
- Validation: 15% of identities.
- Testing: 15% of identities.
This prevents images of the same identity from leaking across these identity-disjoint splits. Because this split evaluates unseen identities, also create a separate clustering evaluation protocol in which each evaluation identity has multiple images available to be grouped together.
6. Face grouping pipeline
Step 1 – Image ingestion
- Load supported image formats.
- Validate files and record image metadata.
- Handle unreadable or corrupted images.
- Assign a unique image ID.
Step 2 – Face detection
Use RetinaFace to identify faces in each photograph. Store bounding boxes, landmarks, and detector confidence values. A photograph may contain zero, one, or multiple faces.
Step 3 – Face alignment and preprocessing
Use detected landmarks to align face crops. Apply the input normalization expected by the selected embedding model.
Step 4 – Face embedding extraction
Use a pretrained ArcFace-compatible model to generate a fixed-length feature vector for each face.

For the initial baseline, keep the embedding model frozen. If the labelled dataset and evaluation results justify it, investigate fine-tuning with a metric-learning objective such as ArcFace loss or triplet loss.
Step 5 – Similarity calculation
Compare normalized embeddings with cosine similarity:
cosine_similarity(a, b) = (a · b) / (||a|| * ||b||)
Similarity thresholds must be selected using validation data for the chosen model and dataset. A universal threshold should not be assumed.
Step 6 – Clustering
Apply DBSCAN or HDBSCAN to group similar embeddings without requiring the number of people in advance. Faces that do not fit a reliable cluster can remain unassigned.
Step 7 – Gallery generation
Display each cluster as an anonymous person group. Include a review workflow so users can correct false merges and false splits.
7. Repository structure
The proposed repository layout is:
FaceCluster/
│
├── dataset/
│   ├── raw/
│   ├── processed/
│   ├── train/
│   ├── validation/
│   └── test/
│
├── model/
│   ├── notebooks/
│   │   ├── 01_dataset_analysis.ipynb
│   │   ├── 02_face_detection.ipynb
│   │   ├── 03_embedding_extraction.ipynb
│   │   └── 04_face_clustering.ipynb
│   │
│   ├── src/
│   │   ├── preprocessing.py
│   │   ├── face_detector.py
│   │   ├── embedding_model.py
│   │   ├── similarity.py
│   │   └── clustering.py
│   │
│   └── evaluation/
│
├── backend/
│   └── app/
│       ├── main.py
│       ├── routes/
│       ├── services/
│       └── database/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
│
├── experiments/
├── models/
├── outputs/
├── ARCHITECTURE_FLOW.md
├── requirements.txt
├── .gitignore
└── README.md
This structure is a blueprint. Add files as their corresponding phases are implemented.
8. Getting started
Prerequisites
- Python 3.11 recommended for the initial environment.
- Node.js LTS and npm for the React frontend.
- Git.
- Sufficient disk space for the dataset and generated outputs.
- A compatible GPU is helpful for larger experiments, but the initial pipeline can be tested on CPU with a small sample.
Clone the repository
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd FaceCluster
Create a Python environment
Windows PowerShell:
python -m venv .venv
.venv\Scripts\Activate.ps1
macOS / Linux:
python3 -m venv .venv
source .venv/bin/activate
Install Python dependencies
After creating and maintaining the root requirements.txt:
pip install -r requirements.txt
Initial data-analysis dependencies can include:
pip install numpy pandas matplotlib opencv-python pillow scikit-learn tqdm jupyter
Install PyTorch and the selected face detection / embedding packages according to their official installation instructions and your hardware configuration.
Run the notebooks
jupyter notebook
Start with the dataset analysis notebook:
model/notebooks/01_dataset_analysis.ipynb
Run the backend
Once the FastAPI application and dependencies have been implemented:
uvicorn app.main:app --reload
The interactive API documentation is normally available at:
http://127.0.0.1:8000/docs
Run the frontend
Once the React application has been created:
cd frontend
npm install
npm run dev
The development URL will be printed by Vite in the terminal.
9. Phase-wise implementation plan
- [ ] Phase 1 – Dataset preparation
  - [ ] Download an approved dataset.
  - [ ] Parse identity annotations.
  - [ ] Validate image files.
  - [ ] Generate dataset statistics.
  - [ ] Create identity-aware data splits.
  - [ ] Save a dataset manifest.
- [ ] Phase 2 – Face detection
  - [ ] Integrate RetinaFace.
  - [ ] Detect multiple faces per image.
  - [ ] Save bounding boxes and landmarks.
  - [ ] Align and crop detected faces.
  - [ ] Review detection failures.
- [ ] Phase 3 – Embedding extraction
  - [ ] Integrate an ArcFace-compatible pretrained model.
  - [ ] Generate one embedding per detected face.
  - [ ] Normalize and save embeddings.
  - [ ] Record model version and preprocessing settings.
- [ ] Phase 4 – Similarity computation
  - [ ] Implement cosine similarity.
  - [ ] Analyze genuine and impostor similarity scores.
  - [ ] Select operating thresholds using validation data.
- [ ] Phase 5 – Face clustering
  - [ ] Implement DBSCAN.
  - [ ] Experiment with HDBSCAN.
  - [ ] Tune clustering parameters.
  - [ ] Handle outliers and unassigned faces.
- [ ] Phase 6 – Evaluation
  - [ ] Calculate verification metrics.
  - [ ] Calculate clustering metrics.
  - [ ] Inspect false merges and false splits.
  - [ ] Document failure cases and limitations.
- [ ] Phase 7 – Backend
  - [ ] Create FastAPI application.
  - [ ] Implement image upload endpoints.
  - [ ] Add processing-job management.
  - [ ] Store image, face, and group metadata.
  - [ ] Implement user correction endpoints.
- [ ] Phase 8 – Frontend
  - [ ] Build upload interface.
  - [ ] Build person-wise photo gallery.
  - [ ] Add group details.
  - [ ] Add merge, split, rename, and reassignment controls.
  - [ ] Add processing and error states.
- [ ] Phase 9 – Integration and deployment
  - [ ] Connect React and FastAPI.
  - [ ] Test end-to-end processing.
  - [ ] Add access controls and deletion workflows.
  - [ ] Deploy and document the application.
10. Evaluation strategy
Evaluation should cover both face verification and unsupervised grouping.
Evaluation area	Suggested metrics
Face detection	Precision, recall, average precision (when box annotations are available)
Face verification	ROC-AUC, true accept rate at a stated false accept rate
Clustering	Adjusted Rand Index (ARI), Normalized Mutual Information (NMI)
Group quality	Pairwise precision, pairwise recall, cluster purity
Practical performance	Processing time, memory usage, unassigned-face rate


Report:
- Dataset and identity split.
- Number of images and identities.
- Detector and embedding-model versions.
- Similarity metric and clustering parameters.
- Threshold-selection procedure.
- Hardware and processing time.
- Failure cases, including poor lighting, occlusion, pose changes, low resolution, and similar-looking faces.
11. API plan
The following endpoints are proposed for the future backend; they are not implemented yet.
Method	Endpoint	Purpose
POST	/images/upload	Upload permitted photographs
POST	/processing/start	Start face detection and grouping
GET	/processing/{job_id}	Check processing status
GET	/groups	List generated person groups
GET	/groups/{group_id}	Retrieve a group's photographs
PATCH	/faces/{face_id}/group	Reassign a face after review
DELETE	/images/{image_id}	Delete an image and associated derived data


12. Privacy and responsible use
Face images and face embeddings are sensitive biometric information.
- Process only photographs for which you have appropriate permission and a lawful basis.
- Follow dataset licenses, consent requirements, and applicable privacy laws.
- Prefer local processing for a personal-photo prototype.
- Do not commit private photographs, face crops, embeddings, model secrets, or credentials to GitHub.
- Restrict access to uploaded images and derived biometric data.
- Provide a way to delete source images and their derived face records and embeddings.
- Do not use the project for public-space identification, surveillance, tracking, or consequential decisions.
- Always provide human review because automated clustering can make mistakes.
13. Future enhancements
- Incremental grouping when new photographs are uploaded.
- Duplicate-photo detection.
- Search by selecting a face in the gallery.
- Better handling of group photographs with multiple faces.
- Confidence indicators and a review queue for uncertain assignments.
- Export person-wise albums.
- User-confirmed labels for person groups.
- Scalable vector similarity search.
14. License
Choose a project license before making the repository public. Review the licenses and terms for the dataset, pretrained weights, and third-party libraries separately. A project license does not grant rights to redistribute third-party datasets or model weights.
FaceCluster – Turning photo collections into intelligently organized, person-wise galleries.
