# Interactive Quiz Builder

A modern, responsive React web application for creating, managing, and taking interactive quizzes. Built with React hooks, Tailwind CSS, and local storage persistence.

![Quiz Builder Demo](https://img.shields.io/badge/React-18+-blue.svg)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🌟 Features

### Core Functionality
- **Quiz Creation**: Create quizzes with multiple-choice questions
- **Quiz Management**: Edit, delete, and organize your quizzes
- **Quiz Taking**: Interactive quiz-taking experience with real-time feedback
- **Results Analytics**: Track performance and view detailed statistics
- **Time Limits**: Set optional time constraints for quizzes
- **Progress Tracking**: Visual progress indicators during quiz attempts

### User Experience
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, intuitive interface with smooth animations
- **Dark/Light Themes**: Automatic theme adaptation based on system preferences
- **Local Storage**: All data persists locally in the browser
- **Real-time Updates**: Instant feedback and dynamic content updates

### Quiz Features
- **Multiple Choice Questions**: Support for 4-option multiple choice format
- **Point System**: Customizable points per question
- **Question Management**: Add, edit, delete, and reorder questions
- **Timer Functionality**: Optional countdown timers for time-limited quizzes
- **Progress Tracking**: Real-time progress bar during quiz attempts
- **Results Summary**: Comprehensive results with scoring and time tracking

## 🚀 Quick Start

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/interactive-quiz-builder.git
   cd interactive-quiz-builder
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   yarn start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to see the application running.

### Building for Production

```bash
npm run build
# or
yarn build
```

The build folder will contain the optimized production files ready for deployment.

## 📱 Usage Guide

### Creating Your First Quiz

1. **Access the Dashboard**
   - Open the application to see the main dashboard
   - View statistics for your quizzes and results

2. **Create a New Quiz**
   - Click the "Create Quiz" button
   - Fill in the quiz title and description
   - Set an optional time limit (in minutes, 0 for no limit)

3. **Add Questions**
   - Click "Add Question" to create a new question
   - Enter your question text
   - Fill in four answer options
   - Select the correct answer by clicking the radio button
   - Set point values for each question
   - Repeat for all questions

4. **Save Your Quiz**
   - Click "Save Quiz" when finished
   - Your quiz will appear on the dashboard

### Taking a Quiz

1. **Select a Quiz**
   - From the dashboard, click "Take" on any quiz card
   - Review quiz information (questions count, time limit)

2. **Start the Quiz**
   - Click "Start Quiz" to begin
   - Timer will start if a time limit is set

3. **Answer Questions**
   - Select your answer by clicking on the option
   - Use "Previous" and "Next" buttons to navigate
   - Progress bar shows your advancement through the quiz

4. **Complete the Quiz**
   - Click "Complete Quiz" on the final question
   - View your results with score, percentage, and time taken

### Managing Quizzes

- **Edit**: Click the yellow "Edit" button to modify existing quizzes
- **Delete**: Click the red trash icon to remove quizzes
- **View Stats**: Dashboard shows total quizzes, attempts, and average score

## 🛠 Technical Architecture

### Component Structure

```
QuizBuilder (Main Component)
├── QuizDashboard (Home screen with quiz management)
├── QuizEditor (Create/Edit quiz interface)
└── QuizTaker (Quiz-taking interface with timer)
```

### State Management

The application uses React hooks for state management:

- **useState**: Component-level state for UI interactions
- **useEffect**: Side effects for data persistence and timers
- **Local Storage**: Browser storage for data persistence

### Data Models

#### Quiz Object
```javascript
{
  id: string,
  title: string,
  description: string,
  questions: Question[],
  createdAt: string,
  timeLimitMinutes: number
}
```

#### Question Object
```javascript
{
  id: string,
  type: string,
  question: string,
  options: string[4],
  correctAnswer: number,
  points: number
}
```

#### Result Object
```javascript
{
  id: string,
  quizId: string,
  quizTitle: string,
  correctAnswers: number,
  totalQuestions: number,
  earnedPoints: number,
  totalPoints: number,
  percentage: number,
  completedAt: string,
  timeTaken: number
}
```

## 🎨 Styling and Design

### Tailwind CSS Classes Used
- **Layout**: Flexbox and Grid for responsive layouts
- **Colors**: Blue, green, red, and gray color palettes
- **Typography**: Font weights and sizes for hierarchy
- **Spacing**: Consistent padding and margin scales
- **Shadows**: Subtle shadows for depth and elevation
- **Transitions**: Smooth hover and focus states

### Responsive Breakpoints
- **Mobile**: Default styles (< 768px)
- **Tablet**: md: classes (768px+)
- **Desktop**: lg: classes (1024px+)

## 🧪 Testing

### Manual Testing Checklist

#### Quiz Creation
- [ ] Create quiz with title and description
- [ ] Add multiple questions with options
- [ ] Set correct answers and point values
- [ ] Save quiz successfully
- [ ] Edit existing quiz
- [ ] Delete quiz

#### Quiz Taking
- [ ] Start quiz from dashboard
- [ ] Navigate between questions
- [ ] Select answers
- [ ] Timer functionality (if enabled)
- [ ] Complete quiz and view results
- [ ] Results save correctly

#### Data Persistence
- [ ] Quizzes persist after browser refresh
- [ ] Results persist after browser refresh
- [ ] Data survives browser session end

### Running Tests

```bash
npm test
# or
yarn test
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_VERSION=1.0.0
REACT_APP_QUIZ_STORAGE_KEY=quiz_builder_data
```

### Customization Options

#### Changing Color Scheme
Modify the Tailwind classes in the components:
- Primary: `bg-blue-600`, `text-blue-600`
- Success: `bg-green-600`, `text-green-600`
- Warning: `bg-yellow-600`, `text-yellow-600`
- Danger: `bg-red-600`, `text-red-600`

#### Modifying Question Types
Currently supports multiple choice. To add new types:
1. Update the question model
2. Add new input components in QuizEditor
3. Update the QuizTaker display logic

## 📦 Dependencies

### Core Dependencies
```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "lucide-react": "^0.263.1"
}
```

### Development Dependencies
```json
{
  "tailwindcss": "^3.3.0",
  "@testing-library/react": "^13.4.0",
  "@testing-library/jest-dom": "^5.16.4",
  "@testing-library/user-event": "^13.5.0"
}
```

## 🚀 Deployment

### Netlify Deployment

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   ```bash
   # Install Netlify CLI
   npm install -g netlify-cli
   
   # Deploy
   netlify deploy --prod --dir=build
   ```

### Vercel Deployment

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel --prod
   ```

### GitHub Pages Deployment

1. **Install gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Add to package.json**
   ```json
   {
     "homepage": "https://yourusername.github.io/interactive-quiz-builder",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d build"
     }
   }
   ```

3. **Deploy**
   ```bash
   npm run deploy
   ```

## 🔮 Future Enhancements

### Planned Features
- **Question Types**: True/False, Fill-in-the-blank, Essay questions
- **Image Support**: Add images to questions and answers
- **Import/Export**: JSON import/export functionality
- **Quiz Categories**: Organize quizzes by categories/tags
- **User Authentication**: Multi-user support with accounts
- **Cloud Storage**: Sync data across devices
- **Analytics**: Detailed performance analytics and reporting
- **Quiz Sharing**: Share quizzes with others via links
- **Randomization**: Shuffle questions and answer options
- **Difficulty Levels**: Mark questions with difficulty ratings

### Technical Improvements
- **TypeScript**: Convert to TypeScript for better type safety
- **Unit Tests**: Comprehensive test coverage
- **PWA Support**: Progressive Web App capabilities
- **Accessibility**: WCAG 2.1 compliance
- **Internationalization**: Multi-language support
- **Performance**: Code splitting and lazy loading
- **Offline Support**: Service worker implementation

## 🤝 Contributing

### Getting Started
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Make your changes
4. Write tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

### Code Style Guidelines
- Use functional components with hooks
- Follow React best practices
- Use meaningful variable and function names
- Add comments for complex logic
- Keep components small and focused
- Use Tailwind classes consistently

### Reporting Issues
Please use the GitHub issue tracker to report bugs or request features. Include:
- Description of the issue
- Steps to reproduce
- Expected behavior
- Screenshots if applicable
- Browser/OS information

## 📄 License

This project is licensed under the GNU Public License - see the [LICENSE](https://www.gnu.org/licenses/gpl-3.0.en.html) file for details.

## 🙏 Acknowledgments

- **React Team**: For the excellent React framework
- **Tailwind CSS**: For the utility-first CSS framework
- **Lucide Icons**: For the beautiful icon set
- **Vercel**: For hosting and deployment platform

## 📞 Support

If you encounter any issues or have questions:

1. Check the [FAQ section](#faq)
2. Search existing [GitHub Issues](https://github.com/yourusername/interactive-quiz-builder/issues)
3. Create a new issue if needed
4. Contact: your.email@example.com

## ❓ FAQ

**Q: Can I use this commercially?**
A: Yes, this project is MIT licensed and can be used commercially.

**Q: How is data stored?**
A: All data is stored locally in your browser's localStorage. No data is sent to external servers.

**Q: Can I customize the styling?**
A: Yes, the app uses Tailwind CSS classes that can be easily modified.

**Q: Is mobile responsive?**
A: Yes, the application is fully responsive and works on all device sizes.

**Q: Can I add more question types?**
A: The current version supports multiple choice. You can extend it to add other question types.

**Q: How do I backup my quizzes?**
A: Currently, you can export your browser's localStorage data. Future versions will include export functionality.

---

## 📊 Project Statistics

- **Lines of Code**: ~800 lines
- **Components**: 3 main components
- **Features**: 15+ core features
- **Dependencies**: Minimal (React + Tailwind + Lucide)
- **Browser Support**: Modern browsers (ES6+)

---

*Built with ❤️ using React and Tailwind CSS*
