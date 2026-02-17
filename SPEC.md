# Festivali i Këngës - Manager Game

## Project Overview
- **Project name**: Festivali i Këngës Manager
- **Type**: Browser-based simulation/management game
- **Core functionality**: Manage a fictional contestant through Festivali i Këngës (Albania's Eurovision selection), making strategic decisions to win and represent Albania at Eurovision
- **Target users**: Eurovision fans, casual gamers

## UI/UX Specification

### Layout Structure
- **Header**: Game title with Albanian flag colors (#E41E26 red, #000000 black), contestant name display
- **Main Area**: Tabbed interface with different management sections
- **Status Bar**: Current week, contestant stats (Talent, Popularity, Stamina), money
- **Footer**: Game messages/notifications

### Visual Design
- **Color Palette**:
  - Primary: #E41E26 (Albanian red)
  - Secondary: #000000 (Albanian black)
  - Accent: #FFD700 (Gold for highlights/wins)
  - Background: #1a1a2e (Dark navy)
  - Card backgrounds: #16213e (Darker blue)
  - Text: #eaeaea (Light gray)
  - Success: #4ecca3 (Teal green)
  - Warning: #ff6b6b (Coral red)

- **Typography**:
  - Headings: 'Playfair Display', serif (elegant, Eurovision feel)
  - Body: 'Lato', sans-serif
  - Game title: Bold, 2.5rem

- **Spacing**:
  - Card padding: 20px
  - Section margins: 15px
  - Button padding: 12px 24px

- **Visual Effects**:
  - Card hover: subtle lift with shadow
  - Buttons: gradient backgrounds with glow effect
  - Progress bars with animated fills
  - Fade-in animations for new content
  - Stage spotlight effect for performances

### Components
1. **Contestant Card**: Shows contestant avatar, name, stats
2. **Action Buttons**: Main game actions with hover effects
3. **Stats Display**: Progress bars for each stat
4. **Event Cards**: Random events with decision buttons
5. **Performance Modal**: Animated stage performance view
6. **Results Screen**: Voting results with celebration effects

## Functionality Specification

### Core Features

#### 1. Contestant Creation
- Choose contestant name
- Choose song genre (Pop, Ballad, Dance, Rock)
- Starting stats randomly assigned

#### 2. Game Phases
- **Preparation Phase** (Weeks 1-4): Train, compose, promote
- **Semi-Final Week**: Performance to qualify
- **Final Week**: Final performance against top contestants
- **Eurovision Phase**: If won, represent Albania

#### 3. Actions (Preparation Phase)
- **Rehearse** (+Talent, -Stamina, costs money)
- **Promote** (+Popularity, costs money)
- **Rest** (+Stamina)
- **Compose New Song** (risk: could be better or worse)
- **Do Interview** (+Popularity, risk of controversy)

#### 4. Stats System
- **Talent** (1-100): Affects performance score
- **Popularity** (1-100): Affects jury/televote score
- **Stamina** (1-100): Affects performance quality, depletes with actions
- **Money**: Budget for activities

#### 5. Scoring System
- Each performance scored by: Jury (Talent × random) + Public (Popularity × random)
- Semi-final: Top 10 qualify from 20 contestants
- Final: Top 3 ranked, winner announced

#### 6. Random Events
- Viral social media post
- Wardrobe malfunction
- Illness
- Competitor drama
- Fan meetup gone wrong

### User Interactions
- Click tabs to navigate sections
- Click action buttons to perform activities
- Modal dialogs for important decisions
- Animated transitions between game states

### Edge Cases
- Insufficient money: Show warning, suggest resting
- Low stamina: Force rest or reduce performance
- All contestants eliminated: Game over scenario

## Acceptance Criteria
1. Game loads with contestant creation screen
2. All four game phases are accessible and functional
3. Stats update correctly based on actions
4. Semi-final and final voting works with visible results
5. Random events trigger appropriately
6. Win/lose conditions display correctly
7. Responsive design works on mobile and desktop
8. Animations are smooth and enhance gameplay
9. Albanian cultural elements visible (music, colors, references)
