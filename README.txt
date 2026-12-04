

Run Instructions:

1. Environment:
   - Google Colab recommended
   - Python 3.12
   - GPU suggested for training (T4 or similar)
   
2. Data Preparation:
   - Place your dataset under /data
   - The dataset should include:
       - Shelf images for product detection (YOLO)
       - Cropped/labeled brand images for classifier training
       - Optional: Images for Out-of-Stock detection

3. Training:
   a) Shelf/Product Detection:
      - Train YOLO model on shelf images with annotated bounding boxes
      - Suggested: 50 epochs, batch size 16
      - Monitor loss and mAP for convergence

   b) Brand Classification:
      - Train DenseNet classifier on cropped product images
      - Use categorical cross-entropy loss and Adam optimizer
      - Validation split recommended (80/20 or as appropriate)

   c) Out-of-Stock Detection (optional):
      - Train a separate YOLO model on empty shelf areas
      - Detect shelves with missing products

4. Running Analysis:
   - Input: Shelf images
   - Pipeline:
       1. Detect products on shelf using YOLO
       2. Crop products and classify brand using DenseNet
       3. Detect empty slots with OOS model
       4. Compute Share of Shelf (count-based and area-based)
       5. Flag missing brands or partial out-of-stock

5. Output:
   - All predictions and analysis saved in /output
   - Includes:
       - Cropped product images
       - Predicted shelf images
       - KPIs: total products, brand counts, Share of Shelf, out-of-stock flags

6. Expected Runtime:
   - Shelf detection training: ~2–3 hours (GPU)
   - Brand classifier training: ~1–2 hours
   - Out-of-stock model training: ~2–3 hours
   - Pipeline inference: ~5–10 seconds per image
