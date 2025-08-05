# ❓ FAQ

### Why am I getting "Invalid API key"?

Make sure you set your `OPENAI_API_KEY` in `.env`.

---

### How long are uploaded files stored?

Files are uploaded to AWS S3 with a UUID-based key. Access is time-limited via presigned URLs.

---

### Can I use my own model instead of OpenAI?

Currently no, but you can modify `trivia_generator.py` to plug in a different API.