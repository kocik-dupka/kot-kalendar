# Spec: Kot Kalendar (Calendar of Love)

## Project Overview
A personalized web application for a girlfriend, featuring a daily tear-off calendar with "reasons why I love you". Designed for GitHub Pages.

## Core Features

### 1. Daily Tear-off Calendar (Landing Page)
- **Animation**: On the first visit of the day, an animation shows the previous day's page being torn off to reveal the current date.
- **Logic**: Uses `localStorage` to store the `lastVisitDate`.
  - If `lastVisitDate < currentToday`: Play tear-off animation, then show today's message.
  - If `lastVisitDate == currentToday`: Skip animation, show today's message directly.
- **Content**: Today's date (Day, Month, Year) and a personalized "Reason of the Day".

### 2. Navigation
- A header/navigation bar providing access to:
  - **Home** (The tear-off calendar)
  - **Archive** (The full calendar view)
  - **FAQ** (About the project)

### 3. Archive (Full Calendar)
- **Views**: Toggle between Week, Month, and Year views.
- **Privacy**: Future dates are blurred/locked and cannot be opened.
- **History**: Users can click on past dates to see the "Reason of the Day" for that specific day.

### 4. FAQ Section
- 5 Reasons why this was created:
  1. Care (Забота)
  2. Love (Любовь)
  3. Constant Reminder (Постоянное напоминание)
  4. Digital Memory (Цифровая память)
  5. Surprise (Сюрприз каждый день)

## Technical Stack
- **Frontend**: HTML5, CSS3 (Modern features like CSS Grid/Flexbox), Vanilla JavaScript.
- **Data**: `reasons.json` containing 366 strings.
- **State**: Browser `localStorage`.
- **Hosting**: GitHub Pages.

## Development Phases
1. **Phase 1: Project Setup & Data**: Create the directory structure and the JSON file with reasons.
2. **Phase 2: Core Logic**: Implement the date tracking and message selection logic.
3. **Phase 3: Tear-off Animation**: Create the CSS animation for the calendar.
4. **Phase 4: Archive View**: Build the grid-based calendar view with "locked" future dates.
5. **Phase 5: FAQ & Styling**: Finish the FAQ page and polish the overall design.
6. **Phase 6: Deployment**: Prepare for GitHub Pages.
