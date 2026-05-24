# Ball Path AI 🎾⚽🏀

AI-powered ball trajectory prediction and analysis mobile app built with React Native and Expo.

## Features

- 📸 **Real-time Camera Analysis** - Capture and analyze ball trajectories using your device camera
- 📊 **Performance Analytics** - Track and visualize ball movement patterns and statistics
- 🤖 **AI-Powered** - Advanced computer vision and machine learning for accurate trajectory prediction
- ⚙️ **Customizable Settings** - Configure app preferences and AI model parameters
- 📱 **Cross-Platform** - Works on both iOS and Android devices

## Tech Stack

- **React Native** - Cross-platform mobile development
- **Expo** - Managed React Native framework
- **React Navigation** - Navigation and routing
- **Expo Camera** - Camera access and image capture

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/sonalshetty199-ui/Ball-Path-AI.git
cd Ball-Path-AI
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
expo start
```

### Running the App

- **iOS**: Press `i` in the terminal or scan the QR code with the Expo Go app
- **Android**: Press `a` in the terminal or scan the QR code with the Expo Go app
- **Web**: Press `w` in the terminal

## Project Structure

```
Ball-Path-AI/
├── App.js                 # Main app component with navigation
├── app.json              # Expo configuration
├── package.json          # Dependencies
├── babel.config.js       # Babel configuration
├── src/
│   └── screens/
│       ├── HomeScreen.js       # Home/dashboard screen
│       ├── CameraScreen.js     # Camera capture and analysis screen
│       ├── AnalyticsScreen.js  # Performance analytics screen
│       └── SettingsScreen.js   # App settings screen
└── README.md
```

## Screens

### Home Screen
- Overview of app features
- Quick navigation to main features
- Information about how Ball Path AI works

### Camera Screen
- Real-time camera feed
- Target reticle for ball alignment
- Capture button for analyzing ball trajectories
- AI-powered analysis on captured images

### Analytics Screen
- Performance statistics and metrics
- Historical data visualization
- Average speed and angle calculations
- Tips for optimal results

### Settings Screen
- Notification preferences
- Quality settings
- Dark mode toggle
- App information
- Reset data option

## API Integration (Future)

The app is structured to integrate with a backend API for:
- Advanced AI model inference
- Data persistence and cloud backup
- User authentication and profiles
- Comparative analytics and leaderboards

## Development

### Adding New Screens

1. Create a new file in `src/screens/`
2. Add the screen to the navigation in `App.js`
3. Import and register the navigation route

### Customizing Styles

All screens use React Native StyleSheet for styling. Update the `styles` object at the bottom of each screen file.

### Camera Permissions

The app automatically requests camera permissions. Ensure your app has camera permissions configured in `app.json`.

## Building for Release

### iOS
```bash
expo build:ios
```

### Android
```bash
expo build:android
```

## Troubleshooting

- **Camera not working**: Ensure camera permissions are granted in device settings
- **Expo not starting**: Clear cache with `expo start -c`
- **Dependencies issues**: Delete `node_modules` and run `npm install` again

## Future Enhancements

- [ ] TensorFlow.js integration for on-device ML
- [ ] Cloud synchronization
- [ ] Advanced analytics dashboard
- [ ] Real-time trajectory visualization
- [ ] Video recording and analysis
- [ ] Social sharing features
- [ ] Multiplayer comparisons

## Contributing

Feel free to fork this repository and submit pull requests for any improvements!

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Contact

For questions or support, please open an issue in the repository.

---

**Happy Analyzing! 🚀**
