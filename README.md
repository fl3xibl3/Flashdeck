# Flashdeck
Flashdeck is a free, browser-based firmware flasher for ESP32 boards. Instead of installing USB drivers, Python, and esptool, then working out which file goes at which memory address, you open one web page, choose a tool, pick your board, plug it in, and click flash.

It reads firmware straight from the official GitHub releases of projects like ESP32 Marauder, Bruce, Ghost ESP, and ESP32-DIV. You can also paste any repository that publishes .bin files, save it to your own list, or load a file you already downloaded. The chip is detected automatically, helper files are hidden so the list stays readable, and the page warns you when a file is app-only and needs a board that is already set up. That mistake is the most common reason a board stops booting.

Flashdeck is a single HTML file with no build step and no backend. Nothing is uploaded and no firmware is hosted or modified; everything runs in your browser using the Web Serial API and ESP Web Tools. It works on desktop Chrome and Edge, runs for free on GitHub Pages, and is MIT licensed.
