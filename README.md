# IRCTC Booking Release Calculator

A modern, responsive web application that helps you calculate when IRCTC train ticket booking opens for your desired journey date. The application provides a clean, user-friendly interface with calendar integration features.

## 🚂 Features

- **Date Calculation**: Automatically calculates booking open date (60 days before journey date)
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Calendar Integration**: Add booking reminders to your preferred calendar:
  - Google Calendar
  - Microsoft Outlook
  - Yahoo Calendar
  - Apple Calendar (ICS download)
- **Modern UI**: Beautiful gradient background with glassmorphism design
- **Real-time Updates**: Shows current booking availability
- **Reset Functionality**: Easy reset to start over

## 🎯 How It Works

IRCTC allows booking train tickets up to 60 days in advance from the journey date. This calculator:

1. Takes your desired journey date as input
2. Calculates the booking open date (60 days before)
3. Sets the booking time to 8:00 AM (when bookings typically open)
4. Allows you to add this date to your calendar for reminders

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software or dependencies required

### Installation

1. Clone or download this repository
2. Open `Irctc Booking Release Calculator.html` in your web browser
3. That's it! The application is ready to use

### Usage

1. **Select Journey Date**: Choose your desired train journey date using the date picker
2. **Calculate**: Click "Get Booking Open Date" to see when booking opens
3. **Add to Calendar**: Click "📅 Add to Calendar" to add a reminder to your preferred calendar
4. **Reset**: Use the reset button (↻) to start over

## 📱 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Design Features

- **Glassmorphism UI**: Modern frosted glass effect with backdrop blur
- **IRCTC Branding**: Yellow accent color matching IRCTC's brand
- **Smooth Animations**: Subtle hover effects and transitions
- **Mobile-First**: Responsive design that works on all screen sizes
- **Accessibility**: Proper contrast ratios and keyboard navigation

## 🔧 Technical Details

- **Pure HTML/CSS/JavaScript**: No external dependencies
- **CSS Grid & Flexbox**: Modern layout techniques
- **CSS Custom Properties**: Consistent theming
- **ES6+ JavaScript**: Modern JavaScript features
- **Progressive Enhancement**: Works without JavaScript for basic functionality

## 📅 Calendar Integration

The application supports adding booking reminders to major calendar platforms:

### Google Calendar
- Direct integration with Google Calendar
- Opens in new tab with pre-filled event details

### Microsoft Outlook
- Compatible with Outlook.com and Office 365
- Generates proper Outlook calendar links

### Yahoo Calendar
- Yahoo Calendar integration
- Maintains event formatting

### Apple Calendar
- Downloads ICS file for import
- Compatible with Apple Calendar, Outlook, and other ICS-supporting apps

## 🛠️ Customization

The application uses CSS custom properties for easy theming:

```css
:root {
  --irctc-yellow: #ffdc4d; /* Main accent color */
}
```

You can easily modify colors, fonts, or other styling by updating the CSS variables.

## 📝 License

© 2025 IRCTC Booking Date Calculator by Vedya Anaparthi

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📞 Support

If you encounter any issues or have questions:

1. Check the browser console for any JavaScript errors
2. Ensure you're using a modern web browser
3. Try refreshing the page
4. Open an issue in this repository

## 🔮 Future Enhancements

- [ ] Support for different booking windows (AC vs General)
- [ ] Integration with IRCTC API for real-time data
- [ ] Push notifications for booking reminders
- [ ] Multiple journey date support
- [ ] Export booking schedule as PDF
- [ ] Dark mode toggle

## 📊 Version History

- **v1.0.0** - Initial release with basic calculation and calendar integration

---

**Note**: This is an unofficial tool and is not affiliated with IRCTC. Always verify booking dates on the official IRCTC website.
