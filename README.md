# profile
<!-- Live Typing Header in Miku Cyan (#39C5BB) -->
<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=39C5BB&center=true&vCenter=true&width=600&lines=Hi%2C+I'm+Khushi+Chillal+%F0%9F%91%8B;AI+%26+ML+Engineering+Student+%F0%9F%A4%96;Building+Intelligent+Systems+%26+Chatbots;Exploring+Data%2C+Code+%26+Deep+Learning" alt="Typing SVG" />
  </a>
</div>

from PIL import Image, ImageEnhance

IMAGE_PATH = "108000.jpg"
OUTPUT_TXT = "lily_ascii.txt"
WIDTH = 78  # Good width for GitHub README code blocks
CHARS = " .:-=+*#%@"  # Dark -> bright

img = Image.open(IMAGE_PATH).convert("L")  # Grayscale

# Boost contrast slightly so the petals stand out against the dark background
img = ImageEnhance.Contrast(img).enhance(1.4)
img = ImageEnhance.Brightness(img).enhance(1.15)

# Account for terminal/monospace character aspect ratio (~0.55 height-to-width)
orig_w, orig_h = img.size
height = max(1, int((orig_h / orig_w) * WIDTH * 0.55))
img = img.resize((WIDTH, height), Image.Resampling.LANCZOS)

pixels = img.load()
lines = []

for y in range(height):
    row = []
    for x in range(WIDTH):
        val = pixels[x, y]
        # Push very dark background pixels to space for a cleaner bloom
        if val < 28:
            row.append(" ")
        else:
            idx = min(len(CHARS) - 1, int((val / 255) * (len(CHARS) - 1)))
            row.append(CHARS[idx])
    # Trim trailing spaces on each line
    lines.append("".join(row).rstrip())

# Trim empty top/bottom lines
while lines and lines[0] == "":
    lines.pop(0)
while lines and lines[-1] == "":
    lines.pop()

art = "\n".join(lines)
with open(OUTPUT_TXT, "w", encoding="utf-8") as f:
    f.write(art)

print(art)
print(f"\nSaved to {OUTPUT_TXT}")


       
---

### ⚡ About Me
- 🎓 **Education:** B.E. in Artificial Intelligence & Machine Learning
- 🚀 **Featured Project:** **College Saathi** — An intelligent college assistant chatbot
- 💡 **Focus Areas:** Machine Learning, Natural Language Processing (NLP), and Python Development
- 🌱 **Currently Exploring:** Deep Learning architectures & scalable AI apps

---

### 🛠️ Tech Stack
<div align="left">
  <img src="https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=39C5BB" />
  <img src="https://img.shields.io/badge/TensorFlow-0D1117?style=for-the-badge&logo=tensorflow&logoColor=39C5BB" />
  <img src="https://img.shields.io/badge/PyTorch-0D1117?style=for-the-badge&logo=pytorch&logoColor=39C5BB" />
  <img src="https://img.shields.io/badge/Scikit--Learn-0D1117?style=for-the-badge&logo=scikitlearn&logoColor=39C5BB" />
  <img src="https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=39C5BB" />
  <img src="https://img.shields.io/badge/HTML5_%2F_CSS3-0D1117?style=for-the-badge&logo=html5&logoColor=39C5BB" />
</div>

---

### 📊 Live GitHub Activity
<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Khushichillal&theme=github_dark" />
</div>

<div align="center">
  <img height="165em" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Khushichillal&theme=github_dark" />
  <img height="165em" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Khushichillal&theme=github_dark" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Khushichillal&background=0D1117&border=39C5BB&ring=00F5D4&fire=FF4D94&currStreakLabel=39C5BB&sideLabels=E0F7FA&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=80CBC4" />
</div>

---

### 🌐 Connect With Me
<div align="left">
  <a href="https://www.linkedin.com/in/khushi-c-710a5b331/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=39C5BB" />
  </a>
  <a href="mailto:khushichillal@gmail.com">
    <img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=FF4D94" />
  </a>
</div>
