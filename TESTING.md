# 🧪 Testing Guide

## Quick Local Test

### Test 1: Start a Local Server

**Option A: Python (Built-in)**
```bash
cd "e:/New folder/Letter"
python -m http.server 8000
# Open: http://localhost:8000/sender.html
```

**Option B: Node.js**
```bash
cd "e:/New folder/Letter"
npx http-server
# Open: http://localhost:8080/sender.html
```

**Option C: Direct Browser**
- Open `sender.html` directly (some features may be limited)

### Test 2: Create a Test Letter

1. Open `sender.html` in browser
2. Write a test message: "I love you! ❤️"
3. **Optional**: Upload a test image (find any JPG on your computer)
4. **Optional**: Upload a test audio (find any MP3 on your computer)
5. Click "Generate Link 🔗"
6. You should see:
   - ✅ Link appears in result section
   - ✅ Copy button is clickable
   - ✅ "Copied to clipboard" message appears

### Test 3: View the Letter

1. Click the generated link OR copy it to your browser
2. You should see:
   - ✅ Loading spinner briefly appears
   - ✅ Animated envelope in center
   - ✅ "Click me!" text on envelope
   - ✅ Floating hearts in background
   - ✅ Control buttons (sound 🔊 and close ✕) appear

3. Click the envelope:
   - ✅ Envelope opens with smooth animation
   - ✅ Letter appears with typewriter effect
   - ✅ Message types out character by character
   - ✅ Image displays (if uploaded)
   - ✅ Audio player appears (if uploaded)
   - ✅ Loading controls become active

4. Wait 3+ seconds:
   - ✅ Popup appears: "Will you be mine? ❤️"
   - ✅ Yes/No buttons are interactive

### Test 4: Interactive Elements

**Sound Button Test:**
- Click 🔊 icon → should change to 🔇
- Click again → should change back to 🔊
- Audio should pause/play

**No Button Test:**
- Hover over "No" button in popup
- Button should move away playfully
- Each hover moves it to a new position

**Yes Button Test:**
- Click "Yes" button
- Should see confetti animation
- Should hear success sound
- Message should change to celebration message

**Close Button Test:**
- Click ✕ button
- Letter should close smoothly
- Envelope should reset
- Popup should disappear

### Test 5: Mobile Responsiveness

1. Open DevTools (F12)
2. Click responsive design mode (Ctrl+Shift+M)
3. Test different sizes:
   - iPhone 12: 390px
   - iPad: 768px
   - Desktop: 1920px
4. Verify:
   - ✅ All text is readable
   - ✅ Buttons are touch-friendly
   - ✅ Envelope scales nicely
   - ✅ Letter fits on screen
   - ✅ No horizontal scrolling

### Test 6: Browser Compatibility

Test in at least 2 browsers:
- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge

Common issues to check:
- Animations play smoothly
- Audio works (may need user gesture)
- Copy button works
- All emojis display correctly

### Test 7: Large Files

1. Create a message over 500 characters
2. Send a large image (1-2 MB)
3. Send a long audio file (2-3 MB)
4. Verify:
   - ✅ Link still works
   - ✅ All data loads correctly
   - ✅ No performance issues

### Test 8: Edge Cases

**Test empty message:**
- Click Generate without message
- Should see alert: "Please write a message!"

**Test special characters:**
- Message with emoji: "I love you 💕 forever 🌹"
- Should decode and display correctly

**Test without optional files:**
- Generate link without image or audio
- Letter should still display
- Image/audio sections should hide

**Test browser back button:**
- After viewing letter, click browser back
- Should go back to last page
- Can generate new links

### Test 9: Link Sharing

1. Generate a link
2. Copy it
3. Paste in:
   - Different browser: ✅ Works
   - Private/Incognito window: ✅ Works
   - Mobile phone: ✅ Works
   - Different device: ✅ Works

### Test 10: Performance

Use DevTools Performance tab:
- Page load time: < 2 seconds ✅
- Envelope animation: 60 FPS ✅
- Typewriter effect: Smooth ✅
- No lag on button clicks ✅

## Deployment Testing

After deploying to Vercel:

1. Visit your deployed sender URL
2. Create a test letter
3. Copy the generated receiver link
4. Test on:
   - Desktop browser: ✅
   - Mobile phone: ✅
   - Different browser: ✅
   - Incognito mode: ✅

5. Share the link with a friend
6. Ask them to click it and report:
   - ✅ Did envelope animate?
   - ✅ Did message appear?
   - ✅ Did image show?
   - ✅ Did audio play?
   - ✅ Did popup appear?

## Checklist for Production

- [ ] Both HTML files present
- [ ] No console errors (F12 → Console)
- [ ] All animations smooth
- [ ] Mobile responsive (Ctrl+Shift+M)
- [ ] Tested in 2+ browsers
- [ ] Tested with/without image and audio
- [ ] Copy button works correctly
- [ ] No broken links
- [ ] Audio files load completely
- [ ] Images display correctly
- [ ] Popup works on desktop
- [ ] Popup works on mobile
- [ ] Confetti animation plays
- [ ] Success sound plays

---

## Common Issues & Fixes

### Issue: "No letter found" message
**Fix:** Check URL has `?d=` parameter
```
✅ Correct: receiver.html?d=eyJtc2c...
❌ Wrong: receiver.html
```

### Issue: Image doesn't load
**Fix:** Check image file size (< 5MB), try different format

### Issue: Audio doesn't auto-play
**Fix:** Normal browser restriction, user must click play first

### Issue: Animations not smooth
**Fix:** Close other apps, try different browser, clear cache

### Issue: Text doesn't type out
**Fix:** Check browser console for errors, reload page

### Issue: Copy button doesn't work
**Fix:** Check if HTTPS (localhost works with HTTP)

---

## Performance Benchmarks

**Expected Times:**
- Page load: 0.5-1.5 seconds
- Envelope click to letter show: 0.4 seconds
- Typewriter effect: 1-5 seconds (depends on message length)
- Popup delay: 3 seconds
- Animation FPS: 55-60 FPS

## All Tests Passed? 🎉

You're ready to deploy! Read [DEPLOY.md](DEPLOY.md) for deployment instructions.

---

Need help? Check [README.md](README.md) for troubleshooting guide.
