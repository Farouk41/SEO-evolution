# 🔺 Evolution of SEO: Interactive 3D Pyramid

An interactive **3D visualization** of how Search Engine Optimization has evolved, from the keyword-stuffing days of the 1990s to today's AI- and UX-driven search. Each era is a layer of a pyramid you can rotate, zoom and hover.

![Three.js](https://img.shields.io/badge/Three.js-r128-000000?logo=threedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Single file](https://img.shields.io/badge/single--file-no%20build%20needed-success)

---

## 🗺️ The Five Eras

Built from the bottom (oldest) to the top (newest):

| Layer | Era | Summary |
|---|---|---|
| 🟧 1 | **Wild West Era** | 1990s: basic HTML and unregulated keyword stuffing |
| 🟩 2 | **Google Era** | The rise of Google and ranking driven by backlinks |
| 🟦 3 | **Content Quality** | The era of quality content (Panda & Penguin updates) |
| 🟪 4 | **Mobile & Semantic** | Mobile-first indexing and semantic search |
| 🟥 5 | **AI & UX Era** | Artificial intelligence and user-experience focus |

## 🎮 How to Use

- **Left-click + drag:** rotate the pyramid
- **Scroll:** zoom in and out
- **Hover over a layer:** a popup shows an image and a short description of that era
- A legend panel in the top-left corner color-codes every stage

## ⚙️ How It Works

- **Three.js (r128)** renders the scene: five stacked blocks of decreasing size, ambient + directional lighting and soft shadows.
- **OrbitControls** provides smooth, damped camera movement.
- A **Raycaster** detects which layer the mouse is over and positions the image popup next to the cursor.
- Layer labels are drawn onto a canvas and mapped as textures onto planes, so they stay crisp and readable.
- Everything lives in one `index.html`, with no build step and no dependencies to install.

## 🚀 Run It

**Option 1: open directly**

Double-click `index.html`, or serve it locally:

```bash
git clone https://github.com/Farouk41/SEO-evolution.git
cd SEO-evolution
python3 -m http.server 8000
# open http://localhost:8000
```

**Option 2: host it free with GitHub Pages**

1. Go to **Settings → Pages**
2. Under *Build and deployment*, choose **Deploy from a branch**, then select `main` and `/ (root)`
3. Your visualization will be live at `https://farouk41.github.io/SEO-evolution/`

> An internet connection is required: Three.js is loaded from a CDN and the popup images come from Unsplash.

## 📁 Repository Structure

```
SEO-evolution/
├── index.html    # Complete app: HTML, CSS and JavaScript
└── README.md
```

## 🛠️ Tech Stack

HTML5 · CSS3 · JavaScript · Three.js (WebGL) · OrbitControls

## 👤 Author

**Abdulrahman Farouk**, Machine Learning Engineer Trainee (DEPI · Microsoft ML track)
[LinkedIn](https://www.linkedin.com/in/abdulrahman-farouk-9b679a367/) · [Portfolio](https://my-portfolio-nine-blond-28.vercel.app/) · [GitHub](https://github.com/Farouk41)
