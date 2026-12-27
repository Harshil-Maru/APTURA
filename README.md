# APTURA: VR home walkthroughs

**Live demo:** https://aptura.vercel.app

APTURA lets home buyers walk through an apartment or villa before it's built, on a PC, a phone or a VR headset (designed around the Oculus Quest 2). Builders get a dashboard to list their projects and see interest from buyers.

> This is a front-end prototype. Logins, project data and analytics use sample data in the browser; there is no backend yet.

## Pages
| Page | What it shows |
| --- | --- |
| `index.html` | Landing page: features, how it works, choose PC, mobile or VR walkthrough |
| `signin.html`, `signin2.html` | Sign in and sign up screens |
| `builder.html` | Builder dashboard: add, edit, share or delete projects, with 3D model previews |
| `consumer.html` | Customer dashboard: browse structures by type, 3D previews, find a builder |
| `analytics.html` | Property market analytics with charts (sample figures) |

## Built with
- HTML, CSS and JavaScript
- [`<model-viewer>`](https://modelviewer.dev/) for 3D models (`assets/model/3floor.glb`)
- [Chart.js](https://www.chartjs.org/) for charts
- [Spline](https://spline.design/) viewer on the sign-in page

## Run locally
No build step. Clone the repo and open `index.html`, or serve the folder:
```bash
git clone https://github.com/Harshil-Maru/APTURA.git
cd APTURA
python -m http.server 8000
# open http://localhost:8000
```

## Team
- [Harshil Maru](https://github.com/Harshil-Maru)
- [Ayush Mittal](https://github.com/Ayush-Mittal0405)
- [Dhruvi Ahir](https://github.com/dhruvi-ahir)
