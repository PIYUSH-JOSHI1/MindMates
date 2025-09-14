# MindMates

**MindMates** is a personal mental health and wellness companion web application. It provides users with AI-powered support, professional counseling appointment booking, mental health education, and video chat capabilities.

## Features

- **User Authentication:** Secure signup and login using Firebase Authentication.
- **Book Appointments:** Schedule video consultations with professional mental health counselors.
- **AI-Powered Support:** Receive daily mental health suggestions and personalized recommendations.
- **Myths & Facts:** Learn and dispel common mental health misconceptions.
- **Video Chat:** Secure, browser-based video meetings powered by Jitsi Meet.
- **Responsive Design:** Works seamlessly on desktop and mobile devices.

## Getting Started

1. **Clone or Download the Repository**
2. **Install Dependencies**
   - No backend dependencies required. All frontend libraries are loaded via CDN.
3. **Firebase Setup**
   - Update your Firebase configuration in `index.html` and `login.html` if you use your own Firebase project.
4. **Run Locally**
   - Open `index.html` in your browser to access the login page.
   - Open `login.html` to access the signup page.
   - After login, you are redirected to the main MindMates dashboard.

## File Structure

- `index.html` - Login page
- `login.html` - Signup page
- `afterlogin/index.html` - Main MindMates dashboard (services, booking, video chat, etc.)
- `logo.jpeg` - Project logo
- `style.css` - Custom styles
- `README.md` - This file

## Technologies Used

- HTML, CSS, JavaScript
- [Firebase Authentication](https://firebase.google.com/)
- [Jitsi Meet](https://jitsi.org/)
- [Google Fonts](https://fonts.google.com/)
- [Ionicons](https://ionic.io/ionicons)

## Customization

- **Logo:** Replace `logo.jpeg` with your own branding if desired.
- **Firebase:** Use your own Firebase project credentials for authentication.
- **Jitsi:** Uses public Jitsi Meet servers by default.

## License

This project is for educational and demonstration purposes.
