ADD A NEW PROJECT
1. Copy projects/_template to projects/<your-project>
2. Put bootloader.bin, partitions.bin, firmware.bin in projects/<your-project>/esp32/
   (edit manifest.json if your offsets are different)
3. Add a new entry to projects.json, for example:
   {
     "id": "my-project",
     "name": "My Project",
     "emoji": "🎮",
     "description": "Short description shown on the page.",
     "boards": [
       { "id": "esp32-wroom", "name": "ESP32 WROOM (DevKit)", "chip": "ESP32",
         "manifest": "projects/my-project/esp32/manifest.json", "available": true }
     ]
   }
4. Commit and push. Open the page with Ctrl+F5.
Direct link to a project: https://<user>.github.io/<repo>/#my-project
