# 📚 Chinese Novel Reader

An interactive web application for learning Chinese through reading novels. View Hanzi characters with Pinyin pronunciations and English translations to help accelerate your Chinese language learning.

## 🌐 Live Demo

**Open the app here:** https://valenisval.github.io/chinese-novel-reader/

## ✨ Features

- **📖 Manage Multiple Novels** - Create and store unlimited novels with titles and authors
- **📑 Organized Chapters** - Add chapters to your novels with rich content
- **🔤 Multi-View Modes**
  - Full: Hanzi + Pinyin + Translation
  - Hanzi + Pinyin only
  - Hanzi Only (for advanced learners)
- **📝 Customizable Reading Experience**
  - Adjustable font sizes (Small, Normal, Large, Extra Large)
  - Adjustable line heights (Compact, Normal, Spacious)
- **💾 Local Storage** - All your novels and progress are saved locally in your browser
- **🎨 Beautiful UI** - Modern, responsive design with smooth animations
- **📱 Mobile Friendly** - Works great on desktop, tablet, and mobile devices

## 🚀 How to Use

### Adding a Novel
1. Open the app
2. In the left sidebar, fill in the "Add Novel" form with:
   - Novel title
   - Author name
3. Click "Add Novel"

### Adding a Chapter
1. Select a novel from the sidebar
2. Click the "Add Chapter" button
3. Enter the chapter title
4. Enter the chapter content using the format below

### Content Format

Format your chapter content as:
```
汉字|pinyin|translation|||汉字|pinyin|translation|||汉字|pinyin|translation
```

**Example:**
```
我|wǒ|I|||是|shì|am|||一|yī|a|||个|gè|measure word|||学|xué|study|||生|sheng|student
```

Each word/character entry should have:
- **Hanzi** (Chinese character) before the first `|`
- **Pinyin** (pronunciation) between first and second `|`
- **Translation** (English meaning) after the second `|`
- Entries separated by `|||`

You can also break content into paragraphs with two line breaks (`\n\n`).

### Sample Data

The app comes pre-loaded with a sample from "Dream of the Red Chamber" (红楼梦) by Cao Xueqin to demonstrate how the reader works.

## 💻 Technical Details

- **Pure HTML/CSS/JavaScript** - No external dependencies required
- **Browser Storage** - Uses localStorage API to persist data locally
- **Responsive Design** - Adapts to different screen sizes
- **Cross-browser Compatible** - Works in all modern browsers

## 📦 Installation

### Option 1: Use Online
Simply visit: https://valenisval.github.io/chinese-novel-reader/

### Option 2: Download & Run Locally
1. Clone the repository:
```bash
git clone https://github.com/valenisval/chinese-novel-reader.git
```

2. Navigate to the folder:
```bash
cd chinese-novel-reader
```

3. Open `index.html` in your web browser

## 🎓 Learning Tips

1. **Start with Hanzi + Pinyin + Translation** to get the full context
2. **Progress to Hanzi + Pinyin only** as you improve
3. **Challenge yourself with Hanzi only** mode for advanced practice
4. **Adjust font size and line height** to your reading comfort
5. **Add your own content** - Stories you enjoy make learning more engaging!

## 🌟 Example Content Ideas

- Chinese children's stories
- Simplified excerpts from classic novels
- Modern Chinese short stories
- Famous poems with line-by-line translations
- News articles or blog posts in Chinese

## 🔧 Customization

You can customize the app by editing `index.html`:

- **Colors**: Change the gradient in the CSS (`#667eea`, `#764ba2`)
- **Default settings**: Modify initial view mode, font size, etc.
- **Sample data**: Edit the sample chapter content

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile, etc.)

## 💡 Tips for Adding Content

### Format Guides
- Use `。` for Chinese periods
- Use `，` for Chinese commas
- Use `！` for exclamation marks
- Use `？` for question marks

### Example with Punctuation
```
我|wǒ|I|||很|hěn|very|||高|gāo|happy|||兴|xìng|happy|||。|。|.
```

## 🐛 Troubleshooting

**Q: My data disappeared!**
- A: Data is stored in browser localStorage. Clearing browser cache will delete it. Try using incognito/private mode to test.

**Q: Content isn't displaying correctly**
- A: Make sure you're using the correct format with `|||` separators and `|` between hanzi, pinyin, and translation.

**Q: The page won't load**
- A: Make sure you're accessing it via the GitHub Pages link, or ensure `index.html` is in the root directory if running locally.

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements!

## 📧 Support

For issues, feature requests, or suggestions, please open an issue on the GitHub repository.

---

**Happy Learning! 🎉**

Start your Chinese learning journey today with the Chinese Novel Reader!
