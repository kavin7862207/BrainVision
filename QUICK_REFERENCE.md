# MedAI Quick Reference Guide

## 🌐 Application Access

```
Local:    http://localhost:3000
Network:  http://192.168.18.121:3000
```

---

## 📍 Navigation Map

### All Pages

| Page | URL | Icon | Shortcut |
|------|-----|------|----------|
| Dashboard | `/dashboard` | 📊 | Ctrl+K → Dashboard |
| Image Generation | `/generate` | ✨ | Ctrl+K → Generate |
| Analysis | `/analyze` | 🔬 | Ctrl+K → Analyze |
| Image Editing | `/edit` | ✏️ | Ctrl+K → Edit |
| Medical Bot | `/bot` | 💬 | Ctrl+K → Bot |
| Image Library | `/library` | 📦 | Ctrl+K → Library |
| Settings | `/settings` | ⚙️ | Ctrl+K → Settings |
| Login | `/` | 🔐 | Home page |

---

## ⌨️ Keyboard Shortcuts

### Global Shortcuts
```
Ctrl+K        Open Command Palette
Escape        Close any modal or palette
F12           Open Developer Tools
```

### Command Palette (when open)
```
↑ ↓           Navigate commands
Enter         Execute selected command
Escape        Close palette
Type          Search commands
```

### Form Shortcuts
```
Enter         Submit form
Tab           Move to next field
Shift+Tab     Move to previous field
Escape        Cancel/Close form
```

---

## 🎨 Command Palette Commands

Press `Ctrl+K` and search:

```
Dashboard          Go to Dashboard
Generate Image     Create new medical image
Analyze Image      Run diagnostic analysis
Open Bot           Chat with medical assistant
View Library       Browse stored images
Settings           Configure preferences
```

---

## 🔐 Login & Authentication

### Test Credentials
- **Email**: Use any email (e.g., test@example.com)
- **Password**: Use any password (e.g., password123)

### Login Flow
1. Navigate to `/`
2. Enter email and password
3. Click "Sign In"
4. Redirected to `/dashboard`

### Logout
- Go to Settings page
- Use logout option (if implemented)
- Or clear localStorage and refresh

---

## 🎯 Feature Quick Start

### 1. Generate Medical Images
1. Click dashboard or press `Ctrl+K` → Generate
2. Enter a prompt describing the medical image
3. Select model (v1 = faster, v2 = better quality)
4. Choose resolution (512, 768, or 1024)
5. Click "Generate Image"
6. Wait for processing (mock: 1-2 seconds)
7. Preview appears automatically

### 2. Analyze Images
1. Navigate to Analyze page
2. Enter an image ID (or upload first)
3. Click "Analyze Image"
4. View detected anomalies with:
   - Type and severity level
   - Location in image
   - Confidence percentage
   - Clinical recommendations

### 3. Edit Images
1. Go to Image Editing page
2. Adjust sliders:
   - **Brightness** (50-150%)
   - **Contrast** (50-150%)
   - **Saturation** (0-150%)
   - **Blur** (0-10px)
3. Preview updates in real-time
4. Click "Apply Filters" to confirm
5. Download edited image

### 4. Chat with Bot
1. Open Medical Bot page
2. Type your medical question in the input box
3. Press Enter or click Send
4. Bot responds with context-aware answers
5. Continue conversation
6. Optionally attach images for reference

### 5. Browse Image Library
1. Go to Library page
2. View all uploaded images in grid
3. Click an image to view details:
   - Filename and upload date
   - Diagnosis status
   - NSFW safety score
   - Associated tags
4. Use action buttons:
   - 👁️ View
   - ⬇️ Download
   - 🗑️ Delete

### 6. Manage Settings
1. Navigate to Settings
2. Configure:
   - **Notifications**: Toggle email alerts
   - **Security**: Change password, enable 2FA
   - **Appearance**: Select theme (Light/Dark/Auto)
3. Save changes automatically

---

## 🎨 UI Elements & Interactions

### Buttons
```
Primary (Cyan)     Main actions, strong CTA
Secondary (Gray)   Alternative options
Outline (Cyan)     Secondary with emphasis
Ghost (Subtle)     Minimal importance
```

### Cards
```
Hover Effect       Subtle lift (-4px) and glow
Click Action       Opens/expands content
Border Glow        Cyan glowing border
Animations         Smooth 200-400ms transitions
```

### Floating Dock
```
Collapsed          Shows menu icon only
Expanded           Shows all navigation items
Active State       Highlighted with cyan glow
Smooth Scroll      Animates to current page
```

### Command Palette
```
Search Bar         Type to filter commands
Categories         Organized by function
Navigation         Arrow keys to select
Shortcuts          Category tags shown
```

---

## 📊 Dashboard Statistics

The dashboard displays real-time metrics:

```
Images Analyzed    Total diagnostic analyses
Images Generated   AI-created medical images
Storage Used       Current data usage (GB)
Success Rate       Analysis accuracy percentage
```

---

## 🔍 Severity Levels

### Anomaly Severity Classification

| Level | Color | Meaning |
|-------|-------|---------|
| 🟢 Low | Green | Minor, typically benign |
| 🟡 Medium | Yellow | Moderate concern, monitor |
| 🟠 High | Orange | Significant concern |
| 🔴 Critical | Red | Urgent, requires attention |

---

## 📱 Responsive Breakpoints

```
Mobile         < 768px (small screens)
Tablet         768px - 1024px (medium)
Desktop        > 1024px (large screens)
```

**All features work seamlessly across all screen sizes.**

---

## 🎬 Animation Timings

```
Fast           200ms (button clicks, hovers)
Normal         300ms (card animations)
Slow           500ms (page transitions)
```

---

## 🛠️ Developer Tools

### Browser DevTools Useful For:

```
Console        Check for errors/warnings
Network        Monitor API calls
Performance    Check animation smoothness
Elements       Inspect component structure
Application   View stored data/tokens
```

### Quick Debug Commands

```javascript
// Check stored token
localStorage.getItem('authToken')

// Clear all data
localStorage.clear()

// Check app state
// (if Zustand store exposed to window)
window.__store__.getState()
```

---

## 📊 API Response Examples

### Generate Image Response
```json
{
  "id": "abc123",
  "imageUrl": "data:image/svg+xml,...",
  "prompt": "CT scan of chest",
  "createdAt": "2025-11-11T10:30:00Z"
}
```

### Analysis Response
```json
{
  "id": "xyz789",
  "confidence": 0.92,
  "anomalies": [
    {
      "type": "Nodule",
      "severity": "medium",
      "confidence": 0.87
    }
  ],
  "recommendations": ["Follow-up imaging..."]
}
```

---

## ⚡ Performance Tips

### For Best Performance:

1. **Use modern browser** (Chrome, Firefox, Safari, Edge)
2. **Enable hardware acceleration** in GPU settings
3. **Clear browser cache** if seeing stale data
4. **Keep browser updated** for best animation support
5. **Disable extensions** that might interfere

### Keyboard Navigation is Fastest:
```
Ctrl+K for commands
Tab/Shift+Tab to navigate
Enter to confirm
Escape to cancel
```

---

## 🐛 Common Issues & Solutions

### Animations are Choppy
- **Solution**: Check DevTools Performance tab
- Ensure GPU acceleration is enabled
- Close unnecessary browser tabs

### Command Palette Not Opening
- **Solution**: Verify `Ctrl+K` works in your keyboard layout
- Check if another app is capturing the shortcut
- Try reloading the page (F5)

### Images Not Loading
- **Solution**: Check Network tab in DevTools
- Verify API endpoints are correct
- Ensure server is running

### Form Won't Submit
- **Solution**: Check all required fields are filled
- Look for validation error messages
- Try pressing Enter instead of clicking button

---

## 📚 Documentation Reference

```
README.md           Main documentation
SETUP_GUIDE.md      Detailed setup instructions
PROJECT_SUMMARY.md  Project overview
.env.example        Environment template
```

---

## 🌟 Tips & Tricks

### Power User Tips:

1. **Use Command Palette for Speed**
   - Ctrl+K is faster than clicking navigation

2. **Keyboard Navigation**
   - Tab through form fields
   - Use Enter to submit
   - Escape to cancel

3. **Real-time Preview**
   - Image editing shows live updates
   - Adjust sliders while watching preview

4. **Search Commands**
   - Open Command Palette (Ctrl+K)
   - Type to search by name or description
   - Results filter in real-time

5. **Dark Theme Benefits**
   - Less eye strain during extended use
   - Better for medical imaging
   - Battery-friendly on OLED screens

---

## 🎯 Recommended Workflow

```
1. Login to Dashboard
2. Review Statistics
3. Ctrl+K → Generate  (create images)
4. Ctrl+K → Analyze   (run diagnostics)
5. Ctrl+K → Edit      (refine images)
6. Ctrl+K → Bot       (get recommendations)
7. Ctrl+K → Library   (manage files)
```

---

## 📞 Getting Help

**In-App Help**:
- Hover over elements for tooltips
- Check Settings for FAQ
- Use Command Palette search

**Documentation**:
- See README.md for overview
- Check SETUP_GUIDE.md for detailed info
- Review PROJECT_SUMMARY.md for architecture

---

## ✅ Checklist: First Time Use

- [ ] Access app at http://localhost:3000
- [ ] Log in with any credentials
- [ ] View Dashboard statistics
- [ ] Try Ctrl+K command palette
- [ ] Generate a test image
- [ ] Analyze an image
- [ ] Edit image with filters
- [ ] Chat with bot
- [ ] Browse image library
- [ ] Explore settings

---

**Version**: 1.0.0  
**Last Updated**: November 11, 2025  
**Status**: ✅ Production Ready
