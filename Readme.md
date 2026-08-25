# Hi there 👋, I'm Araf  
### 💻 Software Engineer | ⚛️ Frontend Developer | 📱 React Native Enthusiast  

#!/usr/bin/env bash
# Adds a gh-ascii profile card to the Araf687/Araf687 profile README.
# Run this on YOUR machine (needs the generator on localhost:3000 + your GitHub push access).

set -euo pipefail

GEN="http://localhost:3000/Araf687"
WORKDIR="${1:-$HOME/Araf687}"

# --- 0. sanity: is the generator actually up? -------------------------------
if ! curl -fsS -m 5 "$GEN?theme=dark&cols=120" -o /dev/null; then
  echo "ERROR: nothing answering at $GEN — start the gh-ascii server first." >&2
  exit 1
fi

# --- 1. clone (or reuse) ----------------------------------------------------
if [ -d "$WORKDIR/.git" ]; then
  echo "==> Using existing clone at $WORKDIR"
  cd "$WORKDIR" && git pull --ff-only
else
  echo "==> Cloning into $WORKDIR"
  git clone git@github.com:Araf687/Araf687.git "$WORKDIR"
  cd "$WORKDIR"
fi

# --- 2. find the real README (it is Readme.md, NOT README.md) ---------------
README="$(find . -maxdepth 1 -iname 'readme.md' -printf '%f\n' | head -1)"
if [ -z "$README" ]; then
  README="README.md"
  echo "# Hi there 👋, I'm Araf" > "$README"
  echo "==> No README found, created $README"
else
  echo "==> Editing existing $README"
fi

# --- 3. download both cards -------------------------------------------------
curl -fL "$GEN?theme=dark&cols=120"  -o dark_mode.svg
curl -fL "$GEN?theme=light&cols=120" -o light_mode.svg

for f in dark_mode.svg light_mode.svg; do
  head -c 5 "$f" | grep -q '<' || { echo "ERROR: $f is not SVG — check the generator." >&2; exit 1; }
  echo "    $f  ($(wc -c < "$f") bytes)"
done

# --- 4. LOOK AT THEM before going further -----------------------------------
echo
echo "==> Opening both SVGs. Check the LIGHT one against a white background."
( xdg-open dark_mode.svg  >/dev/null 2>&1 || open dark_mode.svg  ) || true
( xdg-open light_mode.svg >/dev/null 2>&1 || open light_mode.svg ) || true
echo
read -rp "Does the light card read OK on white? [y/N] " LIGHT_OK

# --- 5. build the snippet ---------------------------------------------------
if [[ "$LIGHT_OK" =~ ^[Yy]$ ]]; then
  SNIPPET='<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark_mode.svg" />
  <source media="(prefers-color-scheme: light)" srcset="light_mode.svg" />
  <img alt="Araf687'"'"'s GitHub profile" src="dark_mode.svg" />
</picture>'
else
  SNIPPET='<img alt="Araf687'"'"'s GitHub profile" src="dark_mode.svg" width="100%" />'
  echo "==> Using the dark-only fallback."
fi

# --- 6. insert at top, keep everything else (idempotent) --------------------
if grep -q 'dark_mode.svg' "$README"; then
  echo "==> Card block already present in $README, leaving it alone."
else
  printf '%s\n\n%s' "$SNIPPET" "$(cat "$README")" > "$README.tmp" && mv "$README.tmp" "$README"
fi

# --- 7. commit + push -------------------------------------------------------
git add dark_mode.svg light_mode.svg "$README"
git commit -m "feat: add gh-ascii profile card"
git push origin main

echo
echo "==> Pushed. Open https://github.com/Araf687 and check it renders."
echo "    Also toggle GitHub's theme (Settings > Appearance) to test both cards."

I'm a passionate **Software Engineer** specializing in **frontend development** using React, React Native, and Next.js.  
I love creating **interactive, animation-driven interfaces** that blend functionality with elegant design.

---

### 🚀 About Me  
- 🔭 Currently working at **Digicon Technologies Ltd.**  
- 💼 Experienced with **React, React Native, Next.js, Laravel APIs, and TypeScript**  
- 📱 Built the **BREB Consumer App**, enabling users to manage accounts, bills, and complaints seamlessly  
- ✨ Passionate about **modern UI/UX** and **smooth animations** using **Framer Motion** and **GSAP**  
- 🧠 Constantly exploring new technologies to make user experiences more engaging  
- 🎯 Goal: Build scalable, visually appealing applications that feel alive through motion and interactivity  

---

### 🧰 Tech Stack & Tools  
**Frontend:** React, Next.js, React Native, TypeScript, Tailwind CSS, ShadCN UI  
**Backend:** Node.js (API Development)  
**Others:** React Hook Form, TanStack Table, Embla Carousel, Framer Motion, GSAP, Git  

---

### 📂 Featured Projects  
- 🏠 **BREB Consumer App** – Mobile app for Bangladesh Rural Electrification Board consumers  
- 🌐 **Anfords Website** – Corporate site for Afords Bangladesh Limited  
- 💼 **Company HRMS System** – In-house salary and loan management module  
- 🧑‍🌾 **Farm Monitoring App (Concept)** – GIS-based satellite land monitoring system for farmers  

---

### 📊 GitHub Stats  
![Araf's GitHub stats](https://github-readme-stats.vercel.app/api?username=Araf687&show_icons=true&theme=radical)  
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Araf687&layout=compact&theme=radical)  

---

### 🌐 Connect with Me  
📧 **Email:** arafyeasin@gmail.com  
💼 [LinkedIn](https://www.linkedin.com/in/araf-yeasin)  

---

> “Great design is invisible, but its impact is unforgettable.”
