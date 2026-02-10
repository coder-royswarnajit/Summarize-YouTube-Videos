# 🎥 YouTube Video → AI Notes

A simple AI pipeline that converts any YouTube video with subtitles into **clear, structured notes** using Python and a Transformer-based summarization model.

This project demonstrates how to orchestrate transcript extraction, intelligent text chunking, and model-driven summarization into a practical content-curation tool — all inside a single Google Colab notebook.

---

## 🚀 What This Project Does

- Fetches subtitles directly from a YouTube video
- Breaks long transcripts into manageable chunks
- Uses an instruction-tuned model to summarize each chunk
- Produces readable bullet-point notes from long videos
- Works efficiently on both CPU and GPU (CUDA)

---

## 🧠 Model & Libraries

Built with the Hugging Face Transformers ecosystem and the Flan-T5 model from Google Research for high-quality summarization.

**Libraries used:**

- youtube-transcript-api
- transformers
- accelerate
- sentencepiece
- torch

---

## 🗂️ Project Format

This project is implemented entirely in **one Google Colab notebook**.  
No separate modules or files are required.

---

## ▶️ How to Use

1. Open the Colab notebook.
2. Install the required libraries.
3. Run the cells to load the model.
4. Paste any YouTube URL when prompted.
5. The notebook generates AI-written notes from the video.

---

## 💡 Core Concepts Demonstrated

- Defensive API handling for transcript extraction
- Sliding window / chunking strategy for long text
- Prompt-based summarization with an encoder–decoder model
- Basic AI orchestration pipeline design

---

## ⚡ Performance

- Runs on CPU
- Significantly faster with NVIDIA GPU (CUDA) enabled in Colab

---

## 🧪 Use Cases

- Converting long lecture playlists into notes
- Summarizing conference talks and tutorials
- Research content curation
- Building a personal AI learning assistant
- Scaling to batch video processing workflows

---

## 🔮 Possible Extensions

- Streamlit or web interface
- Export notes to PDF/Markdown
- Multi-language transcript support
- Replace local model with an API-based LLM
- Playlist or bulk video processing
