# Certificate Register

A small FastAPI service that presents my professional certificates as:

- a **recruiter-friendly web page** with PDF previews, categories and skills
- a **REST API** for the same data

Live deployment: **https://certificates-x0ln.onrender.com**

Access is private. The site only opens for people who have the personal link I sent them.

---

## For recruiters

You received a link that looks like this:

```
https://certificates-x0ln.onrender.com/?token=...
```

1. **Click the link.** There is nothing to log in to and nothing to type.
2. **Wait a moment on the first click.** The site runs on a free hosting plan that goes to sleep when idle, so the first load can take 30 to 60 seconds. If the page looks blank, give it a minute and refresh once.
3. **Browse the register.** Each card shows a preview of the certificate, the issuer, the date and the skills it covers. Use the category buttons at the top to filter.
4. **Click a card** to open the original PDF in a new browser tab. It opens for reading, so there is nothing to download.
5. **Coming back later:** on the same browser you can reopen the plain address (`https://certificates-x0ln.onrender.com`) for 30 days. On a different device or browser, use the original link again.

If you see *"This certificate register is private"*, the link was incomplete. Please use the full link from my message, including everything after the `?`. If it still fails, contact me and I will send a fresh one.

---

## REST API

Interactive documentation is available at `/docs` (Swagger UI) once you have access.

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | The recruiter-facing HTML page |
| GET | `/api/certificates` | List all certificates (newest first). Optional filter: `?category=Cloud` |
| GET | `/api/certificates/{id}` | Details for one certificate |
| GET | `/api/certificates/{id}/pdf` | The original PDF, displayed inline in the browser |
| GET | `/api/certificates/{id}/thumbnail` | PNG preview of the PDF's first page |
| GET | `/api/categories` | List of categories |

### Certificate object

```json
{
  "id": "sql-bootcamp",
  "title": "SQL Bootcamp Certification",
  "issuer": "Example Academy",
  "date": "2024-06",
  "category": "Data",
  "filename": "SQL Bootcamp Certification.pdf",
  "credential_id": null,
  "credential_url": null,
  "skills": ["SQL", "Databases"]
}
```

### Calling the API

Every request needs the access token. In a browser, the personal link takes care of this by setting a cookie. For scripts and tools such as `curl`, send the cookie yourself:

```bash
curl -H "Cookie: cv_access=YOUR_TOKEN" \
  "https://certificates-x0ln.onrender.com/api/certificates"

curl -H "Cookie: cv_access=YOUR_TOKEN" \
  "https://certificates-x0ln.onrender.com/api/certificates?category=Data"
```

Requests without a valid token receive `403 Forbidden`.

---

## How access works

- The server reads a secret from the `ACCESS_TOKEN` environment variable.
- A request is allowed if it carries `?token=<secret>` in the URL, or the `cv_access` cookie that the server sets after the first valid visit (valid for 30 days).
- After the first valid visit the server redirects to the clean address, so the token does not stay in the address bar.
- If `ACCESS_TOKEN` is not set, the gate is off and the site is public.

**The token never lives in this repository.** It is set only as an environment variable on the host. To cut off every existing link, change `ACCESS_TOKEN` on the host and send the new link to the people who should keep access.

> Note: this repository is public, so the PDF files in `certificates/` can be downloaded directly from GitHub. The token only protects the running website, not the repo.

---

## Run it locally

Requirements: Python 3.10 or newer. On Windows, use Git Bash.

```bash
git clone <this-repo-url> Certificates
cd Certificates
python -m venv venv
source venv/Scripts/activate        # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt

export ACCESS_TOKEN="choose-a-token"
uvicorn app.main:app
```

Open `http://localhost:8000/?token=choose-a-token`.

Tips:

- Stop the server with `Ctrl+C` rather than closing the terminal, otherwise a background process can keep port 8000 busy and answer requests with an old configuration.
- Use `--reload` only while editing code.
- Generate a strong token with:
  ```bash
  python -c "import secrets; print(secrets.token_urlsafe(16))"
  ```

---

## Add a new certificate

1. Put the PDF in the `certificates/` folder.
2. Add an entry to `metadata.json`:

   ```json
   {
     "id": "unique-short-name",
     "title": "Certificate Title",
     "issuer": "Issuer Name",
     "date": "2026-11",
     "category": "Cloud",
     "filename": "Exact File Name.pdf",
     "credential_id": null,
     "credential_url": null,
     "skills": ["Skill 1", "Skill 2"]
   }
   ```

   - `id` must be unique.
   - `filename` must match the PDF name exactly, including spaces and capitals.
   - Separate entries with commas, with no comma after the last one.
   - If `credential_id` or `credential_url` is set, the card shows a "Verified" badge.

3. Commit and push. Render redeploys automatically.

---

## Deploy on Render

1. Create a **Web Service** on [render.com](https://render.com) and connect this GitHub repo.
2. Settings:
   - **Build command:** `pip install -r requirements.txt`
   - **Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
   - **Instance type:** Free
3. Under **Environment**, add `ACCESS_TOKEN` with a long random value.
4. Deploy, then check in a private browser window:
   - `https://<your-service>.onrender.com/` shows the "private" message
   - `https://<your-service>.onrender.com/?token=<your-token>` shows the register
5. Send recruiters the second link.

Free services sleep after about 15 minutes without traffic. Open the link yourself a few minutes before sending it so it is awake when they click.

---

## Project layout

```
app/
  main.py          API endpoints and HTML view
  models.py        Certificate data model
  security.py      Token gate middleware
  thumbnails.py    PDF first page to PNG preview (cached)
templates/
  index.html       Recruiter-facing page
static/
  style.css        Page styling
certificates/      The PDF files
metadata.json      Details for each certificate
requirements.txt   Python dependencies
```