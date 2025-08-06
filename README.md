# Animator Portfolio Website

A modern, responsive portfolio website for animators with a blurry background video effect, embedded reels, and social media links.

## Features

- ✨ Blurry background video effect
- 🎬 Embedded YouTube/Vimeo reels
- 📱 Fully responsive design
- 🎨 Modern glassmorphism UI
- 🔗 Social media integration (IMDB, LinkedIn, Resume)
- ⚡ Smooth scrolling and animations
- 📱 Mobile-optimized

## Setup Instructions

### 1. Add Your Background Video
Place your background video file in the `assets` folder and name it `reel-background.mp4`. The video will be automatically blurred and darkened for the background effect.

### 2. Customize Your Information
Edit `index.html` and replace the following placeholders:

- **Your Name**: Replace "Your Name" with your actual name
- **Reel Links**: Replace `YOUR_REEL_ID` with your actual YouTube/Vimeo video IDs
- **Social Links**: Update the URLs for:
  - Resume: `path/to/your/resume.pdf`
  - IMDB: `https://www.imdb.com/name/YOUR_IMDB_ID`
  - LinkedIn: `https://www.linkedin.com/in/YOUR_LINKEDIN_ID`

### 3. Add Your Resume
Place your resume PDF file in the project folder and update the link in the HTML.

### 4. Customize About Section
Edit the about text in the HTML to match your personal description and experience.

## File Structure

```
animator-portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── assets/             # Media files
│   └── reel-background.mp4  # Background video (add your own)
└── README.md           # This file
```

## Customization Options

### Colors
The website uses a purple gradient theme. You can customize colors in `styles.css`:
- Primary gradient: `#667eea` to `#764ba2`
- Text colors: `#ffffff`, `#e0e0e0`
- Background overlay: `rgba(0, 0, 0, 0.4)`

### Background Video Blur
Adjust the blur intensity in `styles.css`:
```css
.background-video {
    filter: blur(8px) brightness(0.3); /* Change 8px to adjust blur */
}
```

### Adding More Reels
To add more reels, copy the `reel-item` div structure in the HTML and update the iframe src with your video ID.

## Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ⚠️ Internet Explorer (limited support)

## Performance Tips

1. **Optimize your background video**: Keep it under 10MB and use MP4 format
2. **Compress images**: If you add any images, compress them for faster loading
3. **Video hosting**: Consider hosting videos on YouTube/Vimeo for better performance

## Troubleshooting

### Background Video Not Playing
- Ensure the video file is named `reel-background.mp4` and placed in the `assets` folder
- Check that the video format is supported (MP4 recommended)
- Some browsers may block autoplay - the site includes a fallback gradient background

### Reels Not Loading
- Verify that your YouTube/Vimeo video IDs are correct
- Ensure the videos are publicly accessible
- Check your internet connection

### Mobile Issues
- The site is fully responsive, but test on your target devices
- Background video may be disabled on some mobile browsers for performance

## Deployment

You can deploy this website to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Any web hosting provider

Simply upload all files to your hosting service and the site will work immediately.

## License

This project is open source and available under the MIT License.

---

**Need help?** Check the code comments or modify the files to suit your specific needs. The structure is designed to be easily customizable! 