# Custom HTML5 Video Player

This project is part of the **JavaScript30 – 30 Day Vanilla JS Coding Challenge** created by Wes Bos. Specifically, it corresponds to **Day 11: Custom HTML5 Video Player**, which focuses on building a fully functional video player interface using only HTML, CSS, and vanilla JavaScript.

You can find the original challenge here: https://javascript30.com/

---

## Overview

The purpose of this project is to implement a custom video player without using external libraries or the browser's built-in controls. All core functionalities are manually built using JavaScript, reinforcing concepts such as DOM manipulation, event handling, and media element interaction.

The player includes:

- Play and pause toggling
- Updating the control button based on playback state
- A custom progress bar with scrubbing
- Volume and playback rate controls
- Skip buttons for jumping backward and forward
- Dynamic UI updates tied to the video's current time and state

---

## Features

### Custom Controls
The project replaces the default video controls with a fully custom interface designed using HTML and CSS.

### Play and Pause Functionality
Users can toggle playback using the play button or by clicking directly on the video element.

### Progress Bar with Scrubbing
A responsive progress bar changes as the video plays. Users can click or drag along the bar to change the current playback position.

### Volume and Playback Rate Sliders
Two range sliders allow real-time adjustment of:
- Volume
- Playback speed

### Skip Buttons
Buttons configured with `data-skip` attributes enable quick jumps forward or backward in the video timeline.

---

## Technologies Used

- **HTML5** for structure and video elements
- **CSS3** for layout and custom styling
- **Vanilla JavaScript (ES6)** for all interactive behavior

This project follows the JavaScript30 requirement of not using external libraries or frameworks.

---

## File Structure

```
/CustomHTML5VideoPlayer
│── index.html
│── scripts.js
│── styles.css
│── README.md
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   ```

2. Open the project folder in your preferred code editor.

3. Launch a local development server (such as the **Live Server** extension in VS Code).

4. Open `index.html` in your browser.

The custom video player should now be fully functional.

---

## Credits

This project was completed as part of the **JavaScript30 Challenge** by Wes Bos.

Original challenge link: https://javascript30.com/

Project: **Day 11 – Custom HTML5 Video Player**
