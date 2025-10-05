# Weather Dashboard Setup Guide

## 🚀 Quick Start

1. **Get your API key** from [OpenWeatherMap](https://openweathermap.org/api)
2. **Replace the API key** in `js/config.js`
3. **Open `index.html`** in your browser
4. **Allow location access** or search for a city

## 📋 Detailed Setup Instructions

### Step 1: Get OpenWeatherMap API Key

1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Navigate to the API keys section
4. Generate a new API key (it may take a few minutes to activate)
5. Copy your API key

### Step 2: Configure the Application

1. Open the file `js/config.js`
2. Replace `YOUR_API_KEY` with your actual API key:
   ```javascript
   const CONFIG = {
       API_KEY: 'your-actual-api-key-here',
       // ... other settings
   };
   ```
3. Save the file

### Step 3: Run the Application

#### Option 1: Direct File Opening
- Simply double-click `index.html` to open in your browser
- Modern browsers may block some features due to CORS policy

#### Option 2: Local Server (Recommended)
Using Python:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Using Node.js (with live-server):
```bash
npm install -g live-server
live-server
```

Using VS Code:
- Install the "Live Server" extension
- Right-click `index.html` and select "Open with Live Server"

## 🎯 Features Overview

### ✅ Current Weather
- **Automatic location detection** using Geolocation API
- **Real-time weather data** including temperature, humidity, wind speed
- **Weather icons** and detailed descriptions
- **Additional metrics** like UV index, dew point, and pressure

### ✅ City Search
- **Smart autocomplete** with city suggestions
- **Global city database** coverage
- **Input validation** and error handling
- **Search history** and preferences

### ✅ 5-Day Forecast
- **Daily forecasts** with high/low temperatures
- **Weather conditions** and probability of precipitation
- **Visual weather icons** for each day
- **Responsive grid layout**

### ✅ Responsive Design
- **Mobile-first** approach
- **Tablet and desktop** optimized layouts
- **Touch-friendly** interface
- **Cross-browser** compatibility

### ✅ Accessibility Features
- **Keyboard navigation** support
- **Screen reader** compatibility
- **High contrast** mode support
- **Focus indicators** and skip links

### ✅ Progressive Enhancement
- **Offline fallback** handling
- **Cached data** for better performance
- **Error recovery** mechanisms
- **Loading states** and feedback

## 🎨 Customization Options

### Theme Configuration
The app automatically adapts themes based on weather conditions:
- **Clear Sky**: Blue gradient background
- **Cloudy**: Gray gradient background
- **Rainy**: Dark blue gradient background
- **Snow**: Purple gradient background
- **Thunderstorm**: Dark gradient background
- **Mist/Fog**: Light gray gradient background

### Units Configuration
In `js/config.js`, you can change the units:
```javascript
const CONFIG = {
    UNITS: 'metric' // 'metric' for Celsius, 'imperial' for Fahrenheit
};
```

### API Configuration
Available configuration options in `js/config.js`:
```javascript
const CONFIG = {
    API_KEY: 'your-api-key',
    BASE_URL: 'https://api.openweathermap.org/data/2.5',
    GEO_URL: 'https://api.openweathermap.org/geo/1.0',
    ICON_URL: 'https://openweathermap.org/img/wn',
    UNITS: 'metric' // 'metric', 'imperial', or 'kelvin'
};
```

## 🔧 Troubleshooting

### Common Issues

#### "API key not configured" Error
- **Solution**: Make sure you've replaced `YOUR_API_KEY` in `js/config.js` with your actual API key
- **Note**: API keys may take 10-15 minutes to activate after creation

#### Location Access Denied
- **Browser Settings**: Enable location access for the website
- **Alternative**: Use the city search feature instead
- **Mobile**: Check device location services are enabled

#### City Not Found
- **Check Spelling**: Ensure the city name is spelled correctly
- **Try Variations**: Use different spellings or include state/country
- **Use Suggestions**: Select from the autocomplete suggestions

#### Weather Data Not Loading
- **Internet Connection**: Check your internet connection
- **API Limits**: Free tier has 1000 calls/day limit
- **Server Issues**: Try refreshing after a few minutes

#### Layout Issues on Mobile
- **Viewport**: Ensure the viewport meta tag is present
- **Browser**: Try a different mobile browser
- **Cache**: Clear browser cache and reload

### Browser Compatibility
- **Chrome/Edge**: 88+ (Full support)
- **Firefox**: 85+ (Full support)
- **Safari**: 13+ (Full support)
- **Mobile**: iOS Safari 13+, Android Chrome 88+

### Performance Optimization
- **Caching**: API responses are cached for 10 minutes
- **Debouncing**: Search input is debounced to reduce API calls
- **Lazy Loading**: Weather icons load as needed
- **Compression**: Enable gzip compression on your server

## 📱 Mobile Usage

### Touch Gestures
- **Tap**: Select cities from suggestions
- **Swipe**: Scroll through forecast cards on mobile
- **Pull-to-refresh**: Refresh weather data (browser dependent)

### Mobile Features
- **Add to Home Screen**: Create a home screen shortcut
- **Offline Support**: Basic functionality works offline
- **Location Services**: Automatic location detection
- **Push Notifications**: Weather alerts (if supported)

## 🔒 Privacy & Security

### Data Collection
- **Location**: Only collected when explicitly granted
- **Search History**: Stored locally in browser
- **No Personal Data**: No personal information is collected or transmitted

### Data Storage
- **Local Storage**: Preferences and recent searches
- **Session Storage**: Temporary data during session
- **Cache**: API responses for performance

### Security Features
- **HTTPS**: Use HTTPS in production
- **API Key**: Keep your API key secure
- **CORS**: Proper cross-origin resource sharing
- **Input Validation**: All user inputs are validated

## 🚀 Production Deployment

### Pre-deployment Checklist
- [ ] Replace API key in `js/config.js`
- [ ] Test all features work correctly
- [ ] Verify responsive design on different devices
- [ ] Check browser console for errors
- [ ] Test with slow network connections

### Hosting Options
- **GitHub Pages**: Free static hosting
- **Netlify**: Free with continuous deployment
- **Vercel**: Free hosting with edge functions
- **Traditional Web Hosting**: Any static file hosting

### Performance Tips
- **Enable Gzip**: Compress CSS/JS files
- **CDN**: Use CDN for Font Awesome icons
- **Minification**: Minify CSS/JS for production
- **Image Optimization**: Optimize any custom images

## 📞 Support

### Getting Help
- **Documentation**: Check this guide first
- **Browser Console**: Look for error messages
- **Network Tab**: Check API requests and responses
- **OpenWeatherMap Status**: Check API service status

### Debug Mode
When running on localhost, debug mode is automatically enabled:
```javascript
// Available debug commands in browser console
weatherDebug.stats()        // View app statistics
weatherDebug.clearCache()   // Clear API cache
weatherDebug.refresh()      // Refresh current weather
weatherDebug.searchCity('London') // Search for specific city
```

### Common Console Commands
```javascript
// Check current configuration
console.log(CONFIG);

// View API cache statistics
weatherDebug.stats().apiStats;

// Clear all data and reset
weatherDebug.clearData();
```

## 📄 License

This project is open source and available under the MIT License. Feel free to use, modify, and distribute as needed.