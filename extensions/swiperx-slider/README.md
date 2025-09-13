# SwiperX Slider - Theme App Extension

A powerful and flexible Swiper slider block for Shopify theme app extensions that supports products, images, and custom content.

## Features

- **Multiple Content Types**: Display products, images, or custom content
- **Responsive Design**: Automatically adapts to different screen sizes
- **Multiple Effects**: Slide, fade, cube, coverflow, flip, and cards transitions
- **Navigation Controls**: Optional navigation arrows, pagination dots, and scrollbar
- **Autoplay Support**: Configurable autoplay with delay settings
- **Loop Mode**: Continuous sliding with loop functionality
- **Customizable**: Extensive settings for slides per view, spacing, and styling

## Installation

1. The SwiperX slider is already included in your theme app extension
2. No additional installation required - uses CDN for Swiper.js library

## Usage

### Adding the Block to a Section

1. In your Shopify admin, go to **Online Store > Themes**
2. Click **Customize** on your active theme
3. Navigate to the section where you want to add the slider
4. Click **Add block** and select **Swiper Slider**

### Configuration Options

#### Content Settings
- **Content Type**: Choose between Products, Images, or Custom Content
- **Product List**: Select products to display (when content type is Products)
- **Maximum Products**: Set the maximum number of products to show
- **Image List**: Select images to display (when content type is Images)
- **Maximum Images**: Set the maximum number of images to show
- **Show Image Captions**: Display image alt text as captions
- **Number of Custom Slides**: Set how many custom slides to create

#### Slider Settings
- **Slides Per View**: Number of slides visible at once (1-6)
- **Space Between Slides**: Gap between slides in pixels (0-100)
- **Transition Effect**: Choose from slide, fade, cube, coverflow, flip, or cards
- **Enable Loop**: Allow continuous sliding
- **Enable Autoplay**: Automatically advance slides
- **Autoplay Delay**: Time between slide transitions (1-10 seconds)

#### Navigation & Controls
- **Show Navigation Arrows**: Display previous/next buttons
- **Show Pagination Dots**: Display slide indicators
- **Show Scrollbar**: Display a scrollbar for navigation

#### Product Display Settings
- **Show Add to Cart Button**: Display add to cart buttons on product slides

#### Custom Slide Settings
- Configure up to 3 custom slides with:
  - Title
  - Content (supports HTML)
  - Image
  - Link URL

## Content Types

### 1. Products
Displays a grid of product cards with:
- Product image
- Product title
- Price (with compare-at price if available)
- Add to cart button (optional)

### 2. Images
Displays a gallery of images with:
- Full-width images
- Optional captions from image alt text
- Responsive sizing

### 3. Custom Content
Displays custom slides with:
- Custom title
- Custom content (HTML supported)
- Custom image
- Custom link

## Responsive Behavior

The slider automatically adjusts based on screen size:
- **Mobile (320px+)**: 1 slide per view
- **Tablet (768px+)**: 2 slides per view (or configured amount if less)
- **Desktop (1024px+)**: Full configured slides per view

## Styling

The slider includes comprehensive CSS styling with:
- Modern card-based design
- Hover effects and transitions
- Responsive navigation controls
- Custom pagination styling
- Loading states

## Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## Dependencies

- Swiper.js v11.2.10 (loaded via CDN)
- Modern browsers with ES6 module support

## Customization

### CSS Customization
You can override the default styles by adding custom CSS to your theme. The main classes to target are:

```css
.swiperx-slider-container {
  /* Container styles */
}

.swiperx-product-card {
  /* Product card styles */
}

.swiperx-image-slide {
  /* Image slide styles */
}

.swiperx-custom-slide {
  /* Custom slide styles */
}
```

### JavaScript Customization
The slider initialization can be customized by modifying the `swiper_init.liquid` snippet.

## Troubleshooting

### Common Issues

1. **Slider not initializing**: Check browser console for JavaScript errors
2. **Images not loading**: Verify image URLs and permissions
3. **Styling issues**: Check for CSS conflicts with theme styles
4. **Mobile responsiveness**: Ensure viewport meta tag is present

### Debug Mode
Add `?debug=true` to your store URL to see console logs for debugging.

## Support

For issues and feature requests, please contact the development team or create an issue in the project repository.

## License

This extension is part of the SwiperX app and follows the same licensing terms.
