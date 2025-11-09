# ID-Card-Generator
from PIL import Image, ImageDraw, ImageFont, ImageOps
import qrcode

# ---------- BASIC CONFIGURATION ----------
name = "ABC"
id_no = "ID105"
role = "Student"
department = "Computer Science"
expiry_date = "2026-12-31"
org_name = "EFGH University"
photo_path = "photo.jpg"    # path to your photo file

# ---------- CARD SIZE & COLORS ----------
CARD_WIDTH = 900
CARD_HEIGHT = 550
BG_COLOR = (255, 255, 255)
ACCENT_COLOR = (30, 100, 200)
TEXT_COLOR = (0, 0, 0)

# ---------- CREATE CANVAS ----------
card = Image.new("RGB", (CARD_WIDTH, CARD_HEIGHT), BG_COLOR)
draw = ImageDraw.Draw(card)

# ---------- TOP HEADER BAR ----------
draw.rectangle([0, 0, CARD_WIDTH, 80], fill=ACCENT_COLOR)
font_title = ImageFont.truetype("arial.ttf", 36)
draw.text((30, 20), org_name, font=font_title, fill=(255, 255, 255))

# ---------- ADD PHOTO ----------
try:
    photo = Image.open(photo_path).convert("RGB")
    photo = ImageOps.fit(photo, (250, 300), Image.LANCZOS)
except:
    # Placeholder if photo missing
    photo = Image.new("RGB", (250, 300), (200, 200, 200))
    d = ImageDraw.Draw(photo)
    d.text((70, 130), "No Photo", fill=(80, 80, 80))

card.paste(photo, (50, 120))

# ---------- ADD TEXT DETAILS ----------
font_bold = ImageFont.truetype("arialbd.ttf", 32)
font_reg = ImageFont.truetype("arial.ttf", 26)

x_text = 330
y = 130
draw.text((x_text, y), f"Name: {name}", font=font_bold, fill=TEXT_COLOR)
y += 50
draw.text((x_text, y), f"ID: {id_no}", font=font_reg, fill=TEXT_COLOR)
y += 40
draw.text((x_text, y), f"Role: {role}", font=font_reg, fill=TEXT_COLOR)
y += 40
draw.text((x_text, y), f"Department: {department}", font=font_reg, fill=TEXT_COLOR)
y += 40
draw.text((x_text, y), f"Expiry: {expiry_date}", font=font_reg, fill=TEXT_COLOR)

# ---------- ADD QR CODE ----------
qr_data = f"{name} | {id_no} | {role} | {department}"
qr = qrcode.make(qr_data)
qr = qr.resize((120, 120))
card.paste(qr, (CARD_WIDTH - 150, CARD_HEIGHT - 150))

# ---------- FOOTER ----------
font_small = ImageFont.truetype("arial.ttf", 18)
draw.text((30, CARD_HEIGHT - 40),
          "This card is property of EFGH University.",
          font=font_small, fill=(80, 80, 80))

# ---------- SAVE CARD ----------
card.save("id_card.png")
print(" ID Card generated successfully: id_card.png")
