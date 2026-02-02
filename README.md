# FS25 Texture Tools Kit

FS25 Texture Tools Kit is a Blender addon designed to help Farming Simulator 25 modders quickly preview and bake dirt and wear masks directly in the viewport.
It provides a non-destructive preview material and one-click baking for clean black & white texture outputs. This addon was created by me and chatgpt for most of it so if you see something thats wrong or could be inmproved feel free to do so. 

Built specifically for FS25 workflows.

✨ Features

Live Dirt & Wear Preview

Toggle a procedural preview material on selected meshes

Adjustable dirt and wear strength in real time

Procedural Wear Detection

Uses geometry pointiness + noise for realistic edge wear

One-Click Mask Baking

Bake Dirt and Wear masks to PNG

2048×2048 black & white textures

Non-Destructive

Original materials are restored when preview is turned off

FS25-Friendly

Designed for vehicle and implement texturing workflows

📦 Requirements

Blender 4.1+

Cycles Render Engine (used for baking)

Tested with Farming Simulator 25 assets

🔧 Installation

Download or clone this repository

Open Blender

Go to Edit → Preferences → Add-ons

Click Install…

Select the .py file

Enable FS25 Texture Tools Kit

You’ll find the panel in:

View3D → Sidebar → FS25

🧭 Usage
1. Set Output Folder

Choose the folder where baked textures will be saved.

2. Adjust Preview Settings

Dirt Amount – Controls dirt intensity

Wear Amount – Controls edge wear spread

Click Update Preview to apply changes.

3. Toggle Preview

Select one or more mesh objects

Click Preview ON

Original materials are stored and restored automatically

4. Bake Masks

With an object selected:

Bake Dirt Mask → objectname_dirt.png

Bake Wear Mask → objectname_wear.png

Textures are saved as:

PNG

2048×2048

Black & white

🧠 How It Works (Technical)

Preview material uses:

Noise textures for dirt variation

Geometry Pointiness for wear detection

Emission shader for clean bake output

Baking is done using:

Cycles

Emit pass

Preview material name:

FS25_PREVIEW

🚜 Intended Use

FS25 vehicle dirt masks

Wear maps for edges and contact points

Quick iteration without touching final materials

Texture authoring before Substance / Photoshop polish

👤 Author

Kelly Modding
Farming Simulator Modding Tools & Assets

📜 License

Free to use and modify for personal and modding projects.
Credit appreciated.
