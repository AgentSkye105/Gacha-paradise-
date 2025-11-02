# Gacha-import os, zipfile

# --- 1. Create base directories ---
base_dir = "gacha_mod_demo"
images_dir = os.path.join(base_dir, "images")
os.makedirs(images_dir, exist_ok=True)

# --- 2. HTML, CSS, and JS content ---
files = {
    "index.html": """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gacha Mod Paradise 🌸</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header>
  <img src="images/logo.png" alt="Logo" class="logo">
  <nav>
    <a href="index.html" class="active">Home</a>
    <a href="mods.html">Mods</a>
    <a href="gallery.html">Gallery</a>
    <a href="about.html">About</a>
  </nav>
</header>
<section class="hero">
  <h2>Welcome to Gacha Mod Paradise 🌈</h2>
  <p>Discover the cutest and most creative mods for Gacha Club! 💕</p>
  <a href="mods.html" class="btn">Explore Mods</a>
</section>
<footer>
  <p>© 2025 Gacha Mod Paradise | Made with 💖 by Fans</p>
</footer>
<script src="script.js"></script>
</body>
</html>""",

    "mods.html": """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mods | Gacha Mod Paradise</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header>
  <img src="images/logo.png" alt="Logo" class="logo">
  <nav>
    <a href="index.html">Home</a>
    <a href="mods.html" class="active">Mods</a>
    <a href="gallery.html">Gallery</a>
    <a href="about.html">About</a>
  </nav>
</header>
<section class="mods">
  <h2>Featured Mods 💫</h2>
  <div class="mod-list">
    <div class="mod-card">
      <img src="images/mod1.jpg" alt="Mod 1">
      <h3>Gacha Star Mod</h3>
      <p>New characters, poses, and pastel outfits!</p>
      <a href="#" class="btn">Download</a>
    </div>
    <div class="mod-card">
      <img src="images/mod2.jpg" alt="Mod 2">
      <h3>Gacha Dream</h3>
      <p>Soft dreamy aesthetic with unique accessories ✨</p>
      <a href="#" class="btn">Download</a>
    </div>
  </div>
</section>
<footer>
  <p>© 2025 Gacha Mod Paradise</p>
</footer>
<script src="script.js"></script>
</body>
</html>""",

    "gallery.html": """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gallery | Gacha Mod Paradise</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header>
  <img src="images/logo.png" alt="Logo" class="logo">
  <nav>
    <a href="index.html">Home</a>
    <a href="mods.html">Mods</a>
    <a href="gallery.html" class="active">Gallery</a>
    <a href="about.html">About</a>
  </nav>
</header>
<section class="gallery">
  <h2>Fan Gallery 🎨</h2>
  <div class="grid">
    <img src="images/gallery1.jpg" alt="Gallery 1">
    <img src="images/gallery2.jpg" alt="Gallery 2">
    <img src="images/gallery3.jpg" alt="Gallery 3">
    <img src="images/gallery4.jpg" alt="Gallery 4">
  </div>
</section>
<footer>
  <p>© 2025 Gacha Mod Paradise</p>
</footer>
<script src="script.js"></script>
</body>
</html>""",

    "about.html": """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>About | Gacha Mod Paradise</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header>
  <img src="images/logo.png" alt="Logo" class="logo">
  <nav>
    <a href="index.html">Home</a>
    <a href="mods.html">Mods</a>
    <a href="gallery.html">Gallery</a>
    <a href="about.html" class="active">About</a>
  </nav>
</header>
<section class="about">
  <h2>About This Site 💖</h2>
  <p>Gacha Mod Paradise is a fan-made hub celebrating creativity in the Gacha community! We showcase mods, art, and stories from talented fans worldwide.</p>
  <p>Disclaimer: This is a fan project and not affiliated with Lunime or Gacha Club.</p>
</section>
<footer>
  <p>© 2025 Gacha Mod Paradise</p>
</footer>
<script src="script.js"></script>
</body>
</html>""",

    "style.css": """body { font-family:'Comic Sans MS', sans-serif; background:#fff0f6; color:#5b3a5a; margin:0; text-align:center; }
header { background:#ffb6c1; padding:10px; border-bottom:3px solid #ff8bb0; }
.logo { width:120px; }
nav a { margin:0 10px; color:white; text-decoration:none; font-weight:bold; }
nav a.active, nav a:hover { text-decoration:underline; }
.hero { padding:60px 20px; background:linear-gradient(#ffe3ed,#fff0f6); }
.btn { background:#ff8bb0; color:white; padding:10px 20px; border-radius:25px; text-decoration:none; display:inline-block; }
.mod-list { display:flex; justify-content:center; flex-wrap:wrap; gap:20px; padding:20px; }
.mod-card { background:white; border-radius:15px; box-shadow:0 2px 6px rgba(0,0,0,0.1); width:300px; padding:15px; }
.mod-card img { width:100%; border-radius:10px; }
.gallery .grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:10px; padding:20px; }
.gallery img { border-radius:15px; width:100%; }
footer { background:#ffb6c1; padding:10px; margin-top:40px; }""",

    "script.js": """console.log("Welcome to Gacha Mod Paradise! 💖");"""
}

# --- 3. Create placeholder images ---
image_files = [
    "logo.png", "mod1.jpg", "mod2.jpg",
    "gallery1.jpg", "gallery2.jpg", "gallery3.jpg", "gallery4.jpg"
]

# Write HTML/CSS/JS files
for fname, content in files.items():
    with open(os.path.join(base_dir, fname), "w", encoding="utf-8") as f:
        f.write(content)

# Create blank placeholder images
for img in image_files:
    with open(os.path.join(images_dir, img), "wb") as f:
        f.write(b"")

# --- 4. Zip the folder ---
zip_name = "gacha_mod_demo.zip"
with zipfile.ZipFile(zip_name, "w", zipfile.ZIP_DEFLATED) as zipf:
    for root, _, file_list in os.walk(base_dir):
        for file in file_list:
            file_path = os.path.join(root, file)
            zipf.write(file_path, os.path.relpath(file_path, base_dir))

print(f"✅ {zip_name} created! Unzip it to view your website locally or upload to GitHub Pages.")
I asked chat gpt to make a Gacha mod😛😛😛
