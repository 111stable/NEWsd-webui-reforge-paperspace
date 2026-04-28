Stable Diffusion WebUI (Reforge) for Paperspace
This is a Jupyter Notebook (.ipynb) script designed to run the Reforge version of Stable Diffusion WebUI (Automatic1111) smoothly on Paperspace.

📌 Features
Reforge Version: Automatically sets up the Reforge version, which is optimized for better performance.

Easy Setup: Pre-configured to download the model (wai16), essential VAEs, Negative Embeddings (bad_prompt, etc.), and Lora.

Error Fixes Included: Contains code to bypass common library conflict errors often encountered in the Paperspace environment.

🚀 How to Use
Create a new project/notebook on Paperspace.

Download webui2.ipynb from this repository and upload it to your Paperspace notebook.

Run the cells in the notebook in order from top to bottom:

(1) Download REFORGE

(2) Download Models

(3) Launch WebUI

Once launched, click the gradio.live link that appears to open the WebUI.
