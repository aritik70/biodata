# Background Image Testing Guide

## What was improved:

### 1. **Template Interface Enhancement**
Added new properties to the Template interface:
- `backgroundSize`: Controls how the background image fits ('cover', 'contain', 'auto', '100% 100%')
- `backgroundPosition`: Controls image positioning (default: 'center')
- `backgroundOpacity`: Controls image opacity (0-1, default: 0.3)

### 2. **Blush Sophistication Template Configuration**
Updated with optimal settings:
```typescript
{
  id: 'elegant-rose-2',
  name: 'Blush Sophistication',
  category: 'Elegant',
  supportsPhoto: true,
  previewImage: '/templates/elegant-rose-2.png',
  backgroundColor: '#F7CAC9',
  backgroundImage: '/templates/blush-sophistication.png',
  backgroundSize: 'cover',           // Fits image to cover entire area
  backgroundPosition: 'center',       // Centers the image
  backgroundOpacity: 0.3,            // 30% opacity for subtle effect
  textColor: '#5D4037',
  accentColor: '#D2691E',
}
```

### 3. **Dual-Layer Background System**
- **Background Layer**: Displays the image with controlled opacity
- **Overlay Layer**: Adds subtle backdrop blur and color overlay for text readability
- **Content Layer**: Text and content with proper z-index positioning

### 4. **Better Image Fitting**
- Uses `backgroundSize: 'cover'` to ensure the image covers the entire template
- Centers the image with `backgroundPosition: 'center'`
- Controls opacity at 30% to maintain text readability
- Adds subtle overlays to enhance contrast

## How to test:

1. **Start the development server:**
   ```bash
   npm run dev
   ```

2. **Open the application:**
   Visit http://localhost:8080/

3. **Select Blush Sophistication template:**
   - Click "Change Template" button
   - Filter by "Elegant" category
   - Look for "Blush Sophistication" template
   - You should see the background image properly fitted in the preview

4. **Test the main preview:**
   - Select the template
   - Fill in some form data
   - The background image should appear behind the content with proper fitting

5. **Test different scenarios:**
   - Try with and without photos
   - Test the PDF export functionality
   - Check responsiveness on different screen sizes

## Expected improvements:

✅ **Template Selector**: Background images now fit properly in preview cards
✅ **Main Preview**: Background images cover the entire template area nicely
✅ **Text Readability**: Content remains readable with subtle overlays
✅ **Proper Scaling**: Images scale correctly without distortion
✅ **Opacity Control**: Background is subtle enough not to interfere with text

## Customization options:

You can now easily adjust the background fitting by modifying these properties in `src/data/templates.ts`:

```typescript
backgroundSize: 'cover'    // Options: 'cover', 'contain', 'auto', '100% 100%'
backgroundPosition: 'center'  // Options: 'center', 'top', 'bottom', 'left', 'right'
backgroundOpacity: 0.3     // Range: 0.1 to 1.0
```

## File locations:
- Template config: `src/data/templates.ts`
- Background image: `public/templates/blush-sophistication.png`
- Components updated:
  - `src/components/TemplateSelector.tsx`
  - `src/components/BiodataPreview.tsx`
  - `src/types/biodata.ts`
