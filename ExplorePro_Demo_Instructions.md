# ExplorePro - Interactive Demo Build Instructions
**For: Frontend Developer**  
**Project:** Production-Ready Interactive Prototype (Investor Demo)  
**Version:** 1.0  
**Last Updated:** November 26, 2025

---

## 🎯 Your Mission

You're building a **fully interactive, beautiful demo** of ExplorePro - think of it as a "movie set" version of the real app. Everything looks and works perfectly, but it's all running on fake data. No backend, no APIs, no database - just a stunning, clickable experience that will impress investors.

**Think:** Netflix demo reel, Tesla showroom experience, Apple product reveal.

---

## 📋 Table of Contents

1. [What You're Building](#what-youre-building)
2. [Technology Setup](#technology-setup)
3. [Design Standards](#design-standards)
4. [Demo Data Requirements](#demo-data-requirements)
5. [Feature-by-Feature Build Guide](#feature-by-feature-build-guide)
6. [User Journeys to Demonstrate](#user-journeys-to-demonstrate)
7. [Polish & Details](#polish--details)
8. [Testing Checklist](#testing-checklist)

---

## What You're Building

### The Big Picture

ExplorePro is "Uber for Tour Guides" - tourists can instantly book local guides or students for tours, with special features like:
- 🎧 **GPS-triggered audio tours** (as you walk, audio automatically plays about landmarks)
- 📍 **Live tracking** (see your guide's location in real-time)
- 💬 **Three types of guides:** Students (budget), Local Experts (premium), Coffee Chat (just hang out)
- 🚣 **Cambridge focus:** Punting tours on the river, walking tours, museum tours

### What Makes This Demo Special

Investors will be able to:
1. **Be a Tourist** - Search, book, and "go on" a tour
2. **Be a Guide** - See earnings, manage tours, create audio waypoints
3. **Be an Admin** - Approve guides, resolve disputes
4. **Experience Magic Moments:**
   - Audio automatically playing as you move on a map
   - Real-time location tracking
   - Seamless payments
   - Beautiful design throughout

---

## Technology Setup

### Stack (Keep It Simple, Make It Beautiful)

```bash
# Use Create React App with TypeScript
npx create-react-app explorepro-demo --template typescript

# Install essential packages
npm install react-router-dom
npm install @react-google-maps/api
npm install framer-motion          # For smooth animations
npm install lucide-react            # Beautiful icons
npm install date-fns                # Date formatting
npm install recharts                # Charts for analytics

# Optional but recommended
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### Project Structure

```
src/
├── components/
│   ├── tourist/              # Tourist-facing components
│   │   ├── HomePage.tsx
│   │   ├── GuideSearch.tsx
│   │   ├── GuideProfile.tsx
│   │   ├── BookingFlow.tsx
│   │   ├── ActiveTour.tsx
│   │   ├── AudioTour.tsx
│   │   └── ReviewSubmission.tsx
│   ├── guide/                # Guide dashboard components
│   │   ├── GuideDashboard.tsx
│   │   ├── Earnings.tsx
│   │   ├── TourBuilder.tsx
│   │   ├── AvailabilityManager.tsx
│   │   └── BookingRequests.tsx
│   ├── admin/                # Admin panel
│   │   ├── GuideApproval.tsx
│   │   ├── DisputeResolution.tsx
│   │   └── Analytics.tsx
│   ├── shared/               # Reusable components
│   │   ├── Map.tsx
│   │   ├── ChatWindow.tsx
│   │   ├── PaymentModal.tsx
│   │   ├── Rating.tsx
│   │   └── Navigation.tsx
│   └── ui/                   # Basic UI elements
│       ├── Button.tsx
│       ├── Input.tsx
│       ├── Card.tsx
│       └── Modal.tsx
├── data/                     # All your mock data
│   ├── guides.ts
│   ├── tours.ts
│   ├── bookings.ts
│   ├── audioWaypoints.ts
│   └── reviews.ts
├── contexts/                 # State management
│   ├── AuthContext.tsx
│   ├── BookingContext.tsx
│   └── TourContext.tsx
├── hooks/                    # Custom hooks
│   ├── useGeolocation.ts
│   ├── useAudioPlayer.ts
│   └── useAnimation.ts
└── utils/
    ├── mockApi.ts            # Simulate API calls with delays
    └── helpers.ts
```

---

## Design Standards

### Visual Style Guide

**Think:** Airbnb meets Uber meets modern Cambridge university

#### Color Palette

```css
/* Primary Colors */
--cambridge-blue: #00B4D8;      /* Main brand color */
--oxford-navy: #003E74;         /* Secondary brand */
--punting-green: #06A77D;       /* Success/Active */
--sunset-orange: #FF6B35;       /* Accents/CTAs */

/* Neutrals */
--off-white: #FAFAFA;
--light-gray: #E5E5E5;
--medium-gray: #9CA3AF;
--dark-gray: #374151;
--almost-black: #1F2937;

/* Semantic */
--success: #10B981;
--warning: #F59E0B;
--error: #EF4444;
--info: #3B82F6;
```

#### Typography

```css
/* Font Family */
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Sizes */
--text-xs: 0.75rem;     /* 12px - captions */
--text-sm: 0.875rem;    /* 14px - body small */
--text-base: 1rem;      /* 16px - body */
--text-lg: 1.125rem;    /* 18px - highlights */
--text-xl: 1.25rem;     /* 20px - card titles */
--text-2xl: 1.5rem;     /* 24px - section headers */
--text-3xl: 1.875rem;   /* 30px - page titles */
--text-4xl: 2.25rem;    /* 36px - hero */

/* Weights */
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

#### Spacing System

```css
/* Use 4px base unit */
--spacing-1: 0.25rem;   /* 4px */
--spacing-2: 0.5rem;    /* 8px */
--spacing-3: 0.75rem;   /* 12px */
--spacing-4: 1rem;      /* 16px */
--spacing-6: 1.5rem;    /* 24px */
--spacing-8: 2rem;      /* 32px */
--spacing-12: 3rem;     /* 48px */
--spacing-16: 4rem;     /* 64px */
```

#### Component Styles

**Buttons:**
```tsx
// Primary CTA
<button className="bg-cambridge-blue text-white px-6 py-3 rounded-lg 
                   font-semibold hover:bg-opacity-90 transition-all
                   shadow-lg hover:shadow-xl">
  Book Now
</button>

// Secondary
<button className="bg-white text-cambridge-blue border-2 border-cambridge-blue
                   px-6 py-3 rounded-lg font-semibold hover:bg-cambridge-blue
                   hover:text-white transition-all">
  View Profile
</button>
```

**Cards:**
```tsx
<div className="bg-white rounded-2xl shadow-md hover:shadow-xl 
                transition-shadow p-6 border border-gray-100">
  {/* Content */}
</div>
```

**Animations:**
```tsx
import { motion } from 'framer-motion';

// Fade in on mount
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4 }}
>
  {/* Content */}
</motion.div>
```

### Design Inspiration

**Reference these for visual quality:**
- Airbnb (clean, trustworthy, photo-focused)
- Uber (simple booking flow, live tracking)
- Spotify (smooth animations, delightful interactions)
- Linear (modern, fast, beautiful)

---

## Demo Data Requirements

### Create These Mock Data Files

#### 1. Guides (`src/data/guides.ts`)

Create **20+ diverse guides** across three categories:

```typescript
export interface Guide {
  id: string;
  firstName: string;
  lastName: string;
  profilePhoto: string;
  category: 'STUDENT' | 'LOCAL' | 'COFFEE_CHAT';
  tier: 'CASUAL' | 'PROFESSIONAL';
  bio: string;
  languages: string[];
  specialties: string[];
  hourlyRate: number;
  rating: number;
  totalReviews: number;
  totalTours: number;
  availableNow: boolean;
  responseRate: number;
  avgResponseTime: number; // seconds
  badges: string[];
  location: {
    lat: number;
    lng: number;
    distance: number; // from user
  };
  verified: boolean;
  joinedDate: string;
}

export const DEMO_GUIDES: Guide[] = [
  {
    id: 'guide-1',
    firstName: 'Emma',
    lastName: 'Chen',
    profilePhoto: 'https://randomuser.me/api/portraits/women/1.jpg',
    category: 'STUDENT',
    tier: 'CASUAL',
    bio: 'Third-year History student at King\'s College. Born and raised in Cambridge, I love sharing the hidden stories behind our beautiful city. I specialize in student life tours and can show you the best spots locals actually go to!',
    languages: ['English', 'Mandarin Chinese'],
    specialties: ['Campus Tours', 'Student Life', 'Hidden Gems', 'Photography Spots'],
    hourlyRate: 25,
    rating: 4.8,
    totalReviews: 34,
    totalTours: 127,
    availableNow: true,
    responseRate: 95,
    avgResponseTime: 180,
    badges: ['RISING_STAR', 'QUICK_RESPONDER', 'STUDENT_VERIFIED'],
    location: {
      lat: 52.2043,
      lng: 0.1149,
      distance: 0.8
    },
    verified: true,
    joinedDate: '2024-09-15'
  },
  {
    id: 'guide-2',
    firstName: 'James',
    lastName: 'Peterson',
    profilePhoto: 'https://randomuser.me/api/portraits/men/2.jpg',
    category: 'LOCAL',
    tier: 'PROFESSIONAL',
    bio: 'Licensed Blue Badge guide with 15 years of experience. I\'ve guided everyone from school groups to celebrities. My passion is bringing Cambridge\'s architectural history to life with engaging stories and fascinating details you won\'t find in guidebooks.',
    languages: ['English', 'French', 'German'],
    specialties: ['Architecture', 'History', 'College Tours', 'Literary Cambridge'],
    hourlyRate: 55,
    rating: 4.9,
    totalReviews: 287,
    totalTours: 1043,
    availableNow: false,
    responseRate: 98,
    avgResponseTime: 120,
    badges: ['TOP_RATED', 'PROFESSIONAL_GUIDE', 'SUPER_GUIDE', 'MULTILINGUAL'],
    location: {
      lat: 52.2053,
      lng: 0.1218,
      distance: 0.3
    },
    verified: true,
    joinedDate: '2022-03-01'
  },
  {
    id: 'guide-3',
    firstName: 'Sophie',
    lastName: 'Williams',
    profilePhoto: 'https://randomuser.me/api/portraits/women/3.jpg',
    category: 'COFFEE_CHAT',
    tier: 'CASUAL',
    bio: 'Cambridge local and coffee enthusiast! I work at a tech startup but love meeting new people and sharing what it\'s like to live in Cambridge. Perfect for informal chats about work, life, or just making friends in the city.',
    languages: ['English'],
    specialties: ['Tech Industry', 'Local Life', 'Coffee Culture', 'Networking'],
    hourlyRate: 20,
    rating: 4.7,
    totalReviews: 18,
    totalTours: 52,
    availableNow: true,
    responseRate: 92,
    avgResponseTime: 240,
    badges: ['FRIENDLY', 'VERIFIED'],
    location: {
      lat: 52.2010,
      lng: 0.1235,
      distance: 1.2
    },
    verified: true,
    joinedDate: '2025-06-20'
  },
  // Add 17+ more guides with variety:
  // - Different nationalities
  // - Mix of male/female/non-binary
  // - Various specialties (punting, cycling, food, nightlife, museums)
  // - Different price points
  // - Some available now, some scheduled only
];
```

**Important:** Use real profile photos from:
- https://thispersondoesnotexist.com/ (AI-generated faces)
- https://randomuser.me/api/portraits/ (demo faces)
- Or create illustrated avatars

#### 2. Tours (`src/data/tours.ts`)

```typescript
export interface Tour {
  id: string;
  guideId: string;
  title: string;
  description: string;
  category: string;
  basePrice: number;
  pricingType: 'PER_HOUR' | 'PER_PERSON' | 'FLAT_RATE';
  durationOptions: number[]; // hours
  capacity: number;
  difficulty: 'Easy' | 'Moderate' | 'Challenging';
  accessibility: string[];
  inclusions: string[];
  exclusions: string[];
  photos: string[];
  rating: number;
  reviewCount: number;
  highlights: string[];
  itinerary: {
    title: string;
    description: string;
    duration: number; // minutes
    location: { lat: number; lng: number };
  }[];
}

export const DEMO_TOURS: Tour[] = [
  {
    id: 'tour-1',
    guideId: 'guide-1',
    title: 'Hidden Cambridge: Student Secrets Tour',
    description: 'Discover Cambridge beyond the tourist trail! I\'ll show you the secret gardens, best photo spots, and local cafes that students actually love. Perfect for first-time visitors who want the authentic experience.',
    category: 'Walking',
    basePrice: 25,
    pricingType: 'PER_HOUR',
    durationOptions: [1.5, 2, 3],
    capacity: 8,
    difficulty: 'Easy',
    accessibility: ['Wheelchair Accessible', 'Family Friendly'],
    inclusions: ['Expert local student guide', 'Photo opportunities', 'Insider tips'],
    exclusions: ['College entrance fees', 'Food & drinks'],
    photos: [
      'https://images.unsplash.com/photo-1523050854058-8df90110c9f1',
      'https://images.unsplash.com/photo-1564769662533-4f00a87b4056',
      'https://images.unsplash.com/photo-1533756065380-d0628d93db34'
    ],
    rating: 4.8,
    reviewCount: 34,
    highlights: [
      'Visit 3 secret college gardens',
      'Best Instagram spots locals use',
      'Coffee at student favorite cafe',
      'Inside tips on Cambridge life'
    ],
    itinerary: [
      {
        title: 'King\'s College View',
        description: 'Start at the iconic King\'s College with the best photo angle',
        duration: 15,
        location: { lat: 52.2045, lng: 0.1165 }
      },
      {
        title: 'Secret Garden Path',
        description: 'Hidden path used by students to avoid crowds',
        duration: 20,
        location: { lat: 52.2038, lng: 0.1180 }
      },
      // Add more stops
    ]
  },
  {
    id: 'tour-2',
    guideId: 'guide-2',
    title: 'Historic Cambridge: 1000 Years of Stories',
    description: 'Journey through a millennium of Cambridge history. From medieval scholars to modern Nobel Prize winners, discover the stories that shaped one of the world\'s greatest universities. Includes entry to 2 historic colleges.',
    category: 'Walking',
    basePrice: 110,
    pricingType: 'FLAT_RATE',
    durationOptions: [2.5],
    capacity: 12,
    difficulty: 'Easy',
    accessibility: ['Wheelchair Accessible'],
    inclusions: [
      'Professional Blue Badge guide',
      'Entry to King\'s College Chapel',
      'Entry to Trinity College',
      'Detailed history booklet'
    ],
    exclusions: ['Lunch', 'Gratuities'],
    photos: [
      'https://images.unsplash.com/photo-1575638935623-88e6d5a4b9b5',
      'https://images.unsplash.com/photo-1512632578888-169bbbc64f33',
      'https://images.unsplash.com/photo-1594717527389-9e1f06bea72d'
    ],
    rating: 4.9,
    reviewCount: 287,
    highlights: [
      'Skip-the-line college entries',
      'King\'s College Chapel interior',
      'Newton\'s apple tree at Trinity',
      'Famous alumni stories'
    ],
    itinerary: [
      {
        title: 'The Old Schools',
        description: 'Medieval university center and stunning architecture',
        duration: 20,
        location: { lat: 52.2043, lng: 0.1149 }
      },
      {
        title: 'King\'s College Chapel',
        description: 'Gothic masterpiece with world-famous choir',
        duration: 40,
        location: { lat: 52.2045, lng: 0.1165 }
      },
      {
        title: 'Trinity College',
        description: 'Newton, Byron, and 32 Nobel Prize winners studied here',
        duration: 35,
        location: { lat: 52.2075, lng: 0.1167 }
      },
      {
        title: 'Mathematical Bridge',
        description: 'Famous wooden bridge built in 1749',
        duration: 15,
        location: { lat: 52.2020, lng: 0.1147 }
      }
    ]
  },
  // IMPORTANT: Create a punting tour!
  {
    id: 'tour-punting',
    guideId: 'guide-1',
    title: 'Cambridge Punting with Audio Tour',
    description: 'Experience the quintessential Cambridge activity! Float down the River Cam past the famous colleges while listening to fascinating stories in your language. Our GPS-triggered audio guides will tell you about each landmark as you glide past.',
    category: 'Punting',
    basePrice: 30,
    pricingType: 'PER_PERSON',
    durationOptions: [0.75], // 45 minutes
    capacity: 12,
    difficulty: 'Easy',
    accessibility: ['Not Wheelchair Accessible'],
    inclusions: [
      'Punt boat ride',
      'Professional punter',
      'GPS audio guide (8 languages)',
      'Life jackets',
      'Blankets (if cold)'
    ],
    exclusions: ['Food & drinks', 'Photos (can purchase separately)'],
    photos: [
      'https://images.unsplash.com/photo-1513635269975-59663e0ac1ad',
      'https://images.unsplash.com/photo-1580541631950-7282082b53ce',
      'https://images.unsplash.com/photo-1583663508901-8e078d8f0bf0'
    ],
    rating: 4.9,
    reviewCount: 524,
    highlights: [
      'Float past 7 historic colleges',
      'See the Mathematical Bridge',
      'Bridge of Sighs photo opportunity',
      'Audio in 8 languages',
      'Perfect for all ages'
    ],
    itinerary: [
      {
        title: 'Mill Lane',
        description: 'Starting point - board your punt here',
        duration: 5,
        location: { lat: 52.2013, lng: 0.1172 }
      },
      {
        title: 'Queen\'s College',
        description: 'Mathematical Bridge - built without nails',
        duration: 3,
        location: { lat: 52.2020, lng: 0.1147 }
      },
      {
        title: 'King\'s College',
        description: 'Iconic chapel view from the river',
        duration: 5,
        location: { lat: 52.2045, lng: 0.1165 }
      },
      {
        title: 'Clare College',
        description: 'Oldest surviving bridge in Cambridge',
        duration: 3,
        location: { lat: 52.2050, lng: 0.1155 }
      },
      {
        title: 'Trinity College',
        description: 'Wren Library - designed by Christopher Wren',
        duration: 4,
        location: { lat: 52.2075, lng: 0.1167 }
      },
      {
        title: 'St John\'s College',
        description: 'Bridge of Sighs - Cambridge\'s most photographed bridge',
        duration: 5,
        location: { lat: 52.2080, lng: 0.1160 }
      },
      {
        title: 'Kitchen Bridge',
        description: 'Turn around point',
        duration: 2,
        location: { lat: 52.2090, lng: 0.1155 }
      },
      {
        title: 'Return Journey',
        description: 'Relax and enjoy the view back',
        duration: 18,
        location: { lat: 52.2013, lng: 0.1172 }
      }
    ]
  },
  // Add more tours: museum tours, cycling tours, food tours, pub crawls, etc.
];
```

#### 3. Audio Waypoints (`src/data/audioWaypoints.ts`)

**This is the MAGIC feature - make it impressive!**

```typescript
export interface AudioWaypoint {
  id: string;
  tourId: string;
  latitude: number;
  longitude: number;
  triggerRadius: number; // meters
  title: string;
  description: string;
  audioFiles: {
    en: string; // Audio file URL
    zh: string;
    es: string;
    fr: string;
    de: string;
    ja: string;
    ko: string;
    ar: string;
  };
  orderIndex: number;
  autoPlay: boolean;
  duration: number; // seconds
  photos: string[];
  funFacts: string[];
}

export const PUNTING_AUDIO_WAYPOINTS: AudioWaypoint[] = [
  {
    id: 'audio-1',
    tourId: 'tour-punting',
    latitude: 52.2020,
    longitude: 0.1147,
    triggerRadius: 30,
    title: 'Mathematical Bridge',
    description: 'Built in 1749, this wooden bridge is famous for its unique design. Legend says it was originally built without bolts or nails - though this is actually a myth!',
    audioFiles: {
      en: '/audio/mathematical-bridge-en.mp3',
      zh: '/audio/mathematical-bridge-zh.mp3',
      es: '/audio/mathematical-bridge-es.mp3',
      fr: '/audio/mathematical-bridge-fr.mp3',
      de: '/audio/mathematical-bridge-de.mp3',
      ja: '/audio/mathematical-bridge-ja.mp3',
      ko: '/audio/mathematical-bridge-ko.mp3',
      ar: '/audio/mathematical-bridge-ar.mp3'
    },
    orderIndex: 1,
    autoPlay: true,
    duration: 45,
    photos: [
      'https://images.unsplash.com/photo-1580541631950-7282082b53ce'
    ],
    funFacts: [
      'The bridge was designed by William Etheridge',
      'It\'s actually the third bridge on this site',
      'Queen\'s College students are traditionally the punters here'
    ]
  },
  {
    id: 'audio-2',
    tourId: 'tour-punting',
    latitude: 52.2045,
    longitude: 0.1165,
    triggerRadius: 35,
    title: 'King\'s College Chapel',
    description: 'This magnificent Gothic chapel took 100 years to build and is home to the world-famous King\'s College Choir. Look up to see the largest fan-vaulted ceiling in the world!',
    audioFiles: {
      en: '/audio/kings-chapel-en.mp3',
      zh: '/audio/kings-chapel-zh.mp3',
      es: '/audio/kings-chapel-es.mp3',
      fr: '/audio/kings-chapel-fr.mp3',
      de: '/audio/kings-chapel-de.mp3',
      ja: '/audio/kings-chapel-ja.mp3',
      ko: '/audio/kings-chapel-ko.mp3',
      ar: '/audio/kings-chapel-ar.mp3'
    },
    orderIndex: 2,
    autoPlay: true,
    duration: 60,
    photos: [
      'https://images.unsplash.com/photo-1575638935623-88e6d5a4b9b5'
    ],
    funFacts: [
      'Construction started in 1446 under Henry VI',
      'The choir performs Christmas carols broadcasted worldwide',
      'The stained glass windows survived the English Civil War'
    ]
  },
  {
    id: 'audio-3',
    tourId: 'tour-punting',
    latitude: 52.2080,
    longitude: 0.1160,
    triggerRadius: 25,
    title: 'Bridge of Sighs',
    description: 'Cambridge\'s most photographed bridge! Built in 1831, it connects the old and new courts of St John\'s College. Despite its name, it\'s nothing like Venice\'s Bridge of Sighs.',
    audioFiles: {
      en: '/audio/bridge-of-sighs-en.mp3',
      zh: '/audio/bridge-of-sighs-zh.mp3',
      es: '/audio/bridge-of-sighs-es.mp3',
      fr: '/audio/bridge-of-sighs-fr.mp3',
      de: '/audio/bridge-of-sighs-de.mp3',
      ja: '/audio/bridge-of-sighs-ja.mp3',
      ko: '/audio/bridge-of-sighs-ko.mp3',
      ar: '/audio/bridge-of-sighs-ar.mp3'
    },
    orderIndex: 3,
    autoPlay: true,
    duration: 50,
    photos: [
      'https://images.unsplash.com/photo-1513635269975-59663e0ac1ad'
    ],
    funFacts: [
      'Named after the Bridge of Sighs in Venice',
      'Students used to sigh here before exams',
      'It\'s actually a covered bridge - you can walk through it!'
    ]
  },
  // Add more waypoints for all stops
];

// **IMPORTANT:** You don't need real audio files for the demo!
// Use these options:
// 1. Text-to-Speech in browser: window.speechSynthesis.speak()
// 2. Free TTS services like ResponsiveVoice
// 3. Or just show "🔊 Playing audio..." with a progress bar
```

#### 4. Reviews (`src/data/reviews.ts`)

```typescript
export interface Review {
  id: string;
  guideId: string;
  tourId: string;
  reviewerName: string;
  reviewerPhoto: string;
  reviewerCountry: string;
  overallRating: number;
  categoryRatings: {
    knowledge: number;
    friendliness: number;
    value: number;
    communication: number;
  };
  comment: string;
  photos: string[];
  helpfulCount: number;
  createdAt: string;
  verified: boolean;
}

export const DEMO_REVIEWS: Review[] = [
  {
    id: 'review-1',
    guideId: 'guide-1',
    tourId: 'tour-1',
    reviewerName: 'Sarah M.',
    reviewerPhoto: 'https://randomuser.me/api/portraits/women/20.jpg',
    reviewerCountry: 'United States',
    overallRating: 5,
    categoryRatings: {
      knowledge: 5,
      friendliness: 5,
      value: 5,
      communication: 5
    },
    comment: 'Emma was absolutely fantastic! As a student herself, she showed us parts of Cambridge that no regular tour would cover. We visited three secret college gardens and got amazing photos. Her insider tips about the best student cafes were perfect. Highly recommend if you want an authentic Cambridge experience!',
    photos: [
      'https://images.unsplash.com/photo-1523050854058-8df90110c9f1',
      'https://images.unsplash.com/photo-1564769662533-4f00a87b4056'
    ],
    helpfulCount: 24,
    createdAt: '2025-10-15T14:30:00Z',
    verified: true
  },
  {
    id: 'review-2',
    guideId: 'guide-2',
    tourId: 'tour-2',
    reviewerName: '张明 (Zhang Ming)',
    reviewerPhoto: 'https://randomuser.me/api/portraits/men/25.jpg',
    reviewerCountry: 'China',
    overallRating: 5,
    categoryRatings: {
      knowledge: 5,
      friendliness: 5,
      value: 5,
      communication: 5
    },
    comment: 'James is incredibly knowledgeable! His passion for Cambridge history is contagious. We learned so much about the architecture and famous alumni. The college entries included were worth it - no waiting in line! Perfect tour for history lovers. 詹姆斯非常专业，强烈推荐！',
    photos: [
      'https://images.unsplash.com/photo-1575638935623-88e6d5a4b9b5'
    ],
    helpfulCount: 18,
    createdAt: '2025-11-10T10:20:00Z',
    verified: true
  },
  // Add 50+ more reviews with variety:
  // - Different ratings (mostly 4-5 stars, a few 3 stars)
  // - Different nationalities
  // - Some with photos, some without
  // - Variety of tour types
  // - Mix of detailed and short reviews
];
```

#### 5. Bookings (`src/data/bookings.ts`)

```typescript
export interface Booking {
  id: string;
  touristName: string;
  guideId: string;
  tourId: string;
  status: 'PENDING' | 'CONFIRMED' | 'IN_PROGRESS' | 'COMPLETED' | 'CANCELLED';
  bookingType: 'INSTANT' | 'SCHEDULED';
  scheduledStart: string;
  actualStart?: string;
  actualEnd?: string;
  durationHours: number;
  partySize: number;
  totalPrice: number;
  commission: number;
  meetingPoint: {
    lat: number;
    lng: number;
    address: string;
  };
  createdAt: string;
}

// Create bookings for different states to show in guide dashboard
export const DEMO_BOOKINGS: Booking[] = [
  // Pending bookings
  {
    id: 'booking-pending-1',
    touristName: 'Maria Rodriguez',
    guideId: 'guide-1',
    tourId: 'tour-1',
    status: 'PENDING',
    bookingType: 'INSTANT',
    scheduledStart: new Date(Date.now() + 300000).toISOString(), // 5 min from now
    durationHours: 2,
    partySize: 3,
    totalPrice: 75,
    commission: 11.25,
    meetingPoint: {
      lat: 52.2043,
      lng: 0.1149,
      address: 'King\'s College Main Gate'
    },
    createdAt: new Date().toISOString()
  },
  // Upcoming confirmed bookings
  {
    id: 'booking-upcoming-1',
    touristName: 'John Smith',
    guideId: 'guide-1',
    tourId: 'tour-punting',
    status: 'CONFIRMED',
    bookingType: 'SCHEDULED',
    scheduledStart: new Date(Date.now() + 3600000).toISOString(), // 1 hour from now
    durationHours: 0.75,
    partySize: 2,
    totalPrice: 60,
    commission: 9,
    meetingPoint: {
      lat: 52.2013,
      lng: 0.1172,
      address: 'Mill Lane Punting Station'
    },
    createdAt: new Date(Date.now() - 86400000).toISOString()
  },
  // Completed bookings (for history)
  {
    id: 'booking-completed-1',
    touristName: 'Sophie Laurent',
    guideId: 'guide-1',
    tourId: 'tour-1',
    status: 'COMPLETED',
    bookingType: 'INSTANT',
    scheduledStart: new Date(Date.now() - 86400000).toISOString(),
    actualStart: new Date(Date.now() - 86400000).toISOString(),
    actualEnd: new Date(Date.now() - 79200000).toISOString(),
    durationHours: 2,
    partySize: 1,
    totalPrice: 50,
    commission: 7.5,
    meetingPoint: {
      lat: 52.2043,
      lng: 0.1149,
      address: 'King\'s College Main Gate'
    },
    createdAt: new Date(Date.now() - 90000000).toISOString()
  }
];
```

---

## Feature-by-Feature Build Guide

### 🏠 Feature 1: Tourist Homepage

**What it looks like:** Think Airbnb homepage meets Uber app

**Key Elements:**

1. **Hero Section**
   ```tsx
   <section className="hero">
     <h1>Discover Cambridge with Local Guides</h1>
     <p>From students to experts - find your perfect guide in seconds</p>
     
     {/* Big CTA button */}
     <button onClick={handleFindGuideNow}>
       Find a Guide Now 📍
     </button>
     
     {/* Or search bar */}
     <div className="search-bar">
       <input placeholder="Where do you want to explore?" />
       <button>Search</button>
     </div>
   </section>
   ```

2. **Three Category Cards**
   ```tsx
   <div className="categories">
     <CategoryCard
       icon="🎓"
       title="Student Guides"
       description="Authentic campus tours from current students"
       priceFrom="£15/hour"
       badge="Budget-Friendly"
     />
     <CategoryCard
       icon="🏛️"
       title="Local Experts"
       description="Professional guides with deep historical knowledge"
       priceFrom="£30/hour"
       badge="Most Popular"
     />
     <CategoryCard
       icon="☕"
       title="Coffee Chat"
       description="Casual meetups with interesting locals"
       priceFrom="£10/hour"
       badge="Relaxed"
     />
   </div>
   ```

3. **Featured Tours Section**
   - Show 3-4 most popular tours with photos
   - Display rating, price, and "Book Now" button

4. **How It Works Section**
   ```
   1. 🔍 Search for guides near you
   2. 📱 Book instantly or schedule ahead
   3. 🎧 Enjoy your tour with live tracking
   4. ⭐ Leave a review to help others
   ```

5. **Trust Badges**
   - "Verified Guides"
   - "Secure Payments"
   - "Live GPS Tracking"
   - "24/7 Support"

**Demo Interactions:**
- Clicking "Find a Guide Now" → Navigate to guide search
- Click category card → Filter search by that category
- Click featured tour → Go to tour detail page

---

### 🔍 Feature 2: Guide Search & Discovery

**What it looks like:** Airbnb search results + Uber driver selection

**Layout:**

```
┌─────────────────────────────────────────────────┐
│  [Filters]  [Sort: Distance ▼]        [Map]    │
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌────────────────────────────────────┐        │
│  │  Guide Card 1 (Available Now)      │        │
│  │  [Photo] Emma Chen                 │        │
│  │  ⭐ 4.8 (34 reviews) • 0.8 km away│        │
│  │  Student • £25/hr • 🎓📷          │        │
│  │  [View Profile]  [Book Now]        │        │
│  └────────────────────────────────────┘        │
│                                                  │
│  ┌────────────────────────────────────┐        │
│  │  Guide Card 2                      │        │
│  │  ...                               │        │
│  └────────────────────────────────────┘        │
│                                                  │
└─────────────────────────────────────────────────┘
```

**Filters Panel:**
```tsx
<div className="filters">
  {/* Availability */}
  <FilterGroup title="Availability">
    <Checkbox label="Available Now" checked={availableNow} />
    <Checkbox label="Today" />
    <Checkbox label="This Week" />
  </FilterGroup>
  
  {/* Category */}
  <FilterGroup title="Guide Type">
    <Radio name="category" value="ALL" label="All Guides" />
    <Radio name="category" value="STUDENT" label="Students" />
    <Radio name="category" value="LOCAL" label="Local Experts" />
    <Radio name="category" value="COFFEE_CHAT" label="Coffee Chat" />
  </FilterGroup>
  
  {/* Price Range */}
  <FilterGroup title="Price Range">
    <RangeSlider min={10} max={60} values={[15, 45]} />
    <span>£15 - £45 per hour</span>
  </FilterGroup>
  
  {/* Language */}
  <FilterGroup title="Languages">
    <Checkbox label="English" />
    <Checkbox label="中文 (Chinese)" />
    <Checkbox label="Español" />
    <Checkbox label="Français" />
  </FilterGroup>
  
  {/* Rating */}
  <FilterGroup title="Minimum Rating">
    <Radio name="rating" value="4.5" label="4.5+ ⭐" />
    <Radio name="rating" value="4" label="4.0+ ⭐" />
    <Radio name="rating" value="3.5" label="3.5+ ⭐" />
  </FilterGroup>
</div>
```

**Guide Card Component:**
```tsx
<div className="guide-card">
  <div className="card-header">
    <img src={guide.profilePhoto} alt={guide.name} />
    <div className="header-info">
      <h3>{guide.firstName} {guide.lastName}</h3>
      <div className="meta">
        <span>⭐ {guide.rating}</span>
        <span>({guide.totalReviews} reviews)</span>
        <span>• {guide.location.distance} km away</span>
      </div>
      {guide.availableNow && (
        <span className="available-badge">🟢 Available Now</span>
      )}
    </div>
  </div>
  
  <div className="card-body">
    <p className="bio">{guide.bio.substring(0, 150)}...</p>
    
    <div className="tags">
      {guide.specialties.slice(0, 3).map(spec => (
        <span className="tag">{spec}</span>
      ))}
    </div>
    
    <div className="languages">
      🌐 {guide.languages.join(', ')}
    </div>
    
    <div className="badges">
      {guide.badges.map(badge => (
        <Badge type={badge} />
      ))}
    </div>
  </div>
  
  <div className="card-footer">
    <div className="pricing">
      <span className="price">£{guide.hourlyRate}</span>
      <span className="per">/hour</span>
    </div>
    <div className="actions">
      <button className="secondary" onClick={() => viewProfile(guide.id)}>
        View Profile
      </button>
      <button className="primary" onClick={() => bookNow(guide.id)}>
        Book Now
      </button>
    </div>
  </div>
</div>
```

**Map View (Optional but impressive):**
```tsx
import { GoogleMap, Marker } from '@react-google-maps/api';

<GoogleMap
  center={{ lat: 52.2053, lng: 0.1218 }} // Cambridge center
  zoom={14}
  mapContainerStyle={{ width: '100%', height: '100%' }}
>
  {guides.map(guide => (
    <Marker
      key={guide.id}
      position={{ lat: guide.location.lat, lng: guide.location.lng }}
      icon={{
        url: guide.availableNow 
          ? '/marker-available.png'
          : '/marker-scheduled.png',
        scaledSize: new google.maps.Size(40, 40)
      }}
      onClick={() => showGuideCard(guide)}
    />
  ))}
</GoogleMap>
```

**Demo Behavior:**
1. On load, show all guides sorted by distance
2. "Available Now" guides show green badge
3. Clicking filter immediately updates results (no loading spinner needed)
4. Clicking "Book Now" → Go to booking flow
5. Clicking "View Profile" → Navigate to guide profile

---

### 👤 Feature 3: Guide Profile Page

**What it looks like:** Airbnb listing page + professional portfolio

**Sections:**

#### 1. Profile Header
```tsx
<div className="profile-header">
  <img src={guide.profilePhoto} className="profile-photo-large" />
  
  <div className="header-content">
    <div className="title-row">
      <h1>{guide.firstName} {guide.lastName}</h1>
      {guide.verified && <VerifiedBadge />}
      {guide.availableNow && (
        <span className="status-online">🟢 Available Now</span>
      )}
    </div>
    
    <div className="subtitle">
      <span className="category-badge">{guide.category}</span>
      <span>⭐ {guide.rating} ({guide.totalReviews} reviews)</span>
      <span>• {guide.totalTours} tours completed</span>
    </div>
    
    <div className="badges-row">
      {guide.badges.map(badge => (
        <Badge type={badge} />
      ))}
    </div>
    
    <div className="quick-stats">
      <Stat icon="⚡" label="Response rate" value={`${guide.responseRate}%`} />
      <Stat icon="⏱️" label="Response time" value={`${Math.round(guide.avgResponseTime / 60)} min`} />
      <Stat icon="🌐" label="Languages" value={guide.languages.length} />
    </div>
    
    <button className="cta-button" onClick={handleBookNow}>
      Book {guide.firstName} Now
    </button>
  </div>
</div>
```

#### 2. About Section
```tsx
<section className="about">
  <h2>About {guide.firstName}</h2>
  <p className="bio">{guide.bio}</p>
  
  <div className="details-grid">
    <DetailItem 
      icon="🎓" 
      label="Specialties" 
      value={guide.specialties.join(' • ')} 
    />
    <DetailItem 
      icon="🌍" 
      label="Languages" 
      value={guide.languages.join(', ')} 
    />
    <DetailItem 
      icon="📅" 
      label="Member since" 
      value={formatDate(guide.joinedDate)} 
    />
  </div>
</section>
```

#### 3. Tours Offered
```tsx
<section className="tours">
  <h2>{guide.firstName}'s Tours</h2>
  
  <div className="tour-cards">
    {tours.filter(t => t.guideId === guide.id).map(tour => (
      <TourCard
        tour={tour}
        compact={true}
        onSelect={() => selectTour(tour.id)}
      />
    ))}
  </div>
</section>
```

#### 4. Reviews Section (Important!)
```tsx
<section className="reviews">
  <div className="reviews-header">
    <h2>⭐ {guide.rating} ({guide.totalReviews} reviews)</h2>
    
    {/* Ratings Breakdown */}
    <div className="ratings-breakdown">
      <RatingBar label="Knowledge" value={4.9} />
      <RatingBar label="Friendliness" value={4.8} />
      <RatingBar label="Value" value={4.7} />
      <RatingBar label="Communication" value={4.9} />
    </div>
  </div>
  
  {/* Review Cards */}
  <div className="reviews-list">
    {reviews.filter(r => r.guideId === guide.id).map(review => (
      <ReviewCard review={review} />
    ))}
  </div>
  
  <button className="load-more">Show All {guide.totalReviews} Reviews</button>
</section>
```

**Review Card:**
```tsx
<div className="review-card">
  <div className="reviewer">
    <img src={review.reviewerPhoto} />
    <div>
      <strong>{review.reviewerName}</strong>
      <span>{review.reviewerCountry} • {formatDate(review.createdAt)}</span>
    </div>
  </div>
  
  <div className="rating">
    <Stars count={review.overallRating} />
    {review.verified && <span className="verified">✓ Verified booking</span>}
  </div>
  
  <p className="comment">{review.comment}</p>
  
  {review.photos.length > 0 && (
    <div className="review-photos">
      {review.photos.map(photo => (
        <img src={photo} alt="Review photo" />
      ))}
    </div>
  )}
  
  <button className="helpful">
    👍 Helpful ({review.helpfulCount})
  </button>
</div>
```

#### 5. Booking Widget (Sticky Sidebar)
```tsx
<aside className="booking-widget sticky">
  <div className="pricing">
    <span className="from">From</span>
    <span className="price">£{guide.hourlyRate}</span>
    <span className="per">/hour</span>
  </div>
  
  {guide.availableNow ? (
    <button className="book-instant" onClick={bookInstant}>
      ⚡ Book Now (Available Instantly)
    </button>
  ) : (
    <div>
      <p>Next available: {guide.nextAvailable}</p>
      <button className="book-scheduled" onClick={bookScheduled}>
        📅 Schedule a Tour
      </button>
    </div>
  )}
  
  <div className="trust-items">
    <TrustItem icon="🔒" text="Secure payment" />
    <TrustItem icon="📍" text="Live GPS tracking" />
    <TrustItem icon="↩️" text="Free cancellation" />
  </div>
  
  <button className="contact" onClick={openChat}>
    💬 Message {guide.firstName}
  </button>
</aside>
```

---

### 📅 Feature 4: Booking Flow

**This needs to be SMOOTH - like booking an Uber**

#### Step 1: Select Tour Type & Duration

```tsx
<div className="booking-step-1">
  <h2>Choose Your Experience</h2>
  
  {/* If instant booking */}
  {guide.availableNow && (
    <div className="instant-option highlighted">
      <div className="option-header">
        <span className="badge">⚡ Available Now</span>
        <h3>Start Tour Immediately</h3>
      </div>
      <p>Emma can meet you in ~15 minutes</p>
      <button onClick={() => selectBookingType('INSTANT')}>
        Book Instant Tour
      </button>
    </div>
  )}
  
  {/* Scheduled booking */}
  <div className="scheduled-option">
    <h3>📅 Schedule for Later</h3>
    <p>Choose your preferred date and time</p>
    
    <DatePicker
      minDate={new Date()}
      selectedDate={selectedDate}
      onChange={setSelectedDate}
    />
    
    <TimePicker
      availableSlots={guide.availableSlots}
      selectedTime={selectedTime}
      onChange={setSelectedTime}
    />
    
    <button onClick={() => selectBookingType('SCHEDULED')}>
      Continue
    </button>
  </div>
  
  {/* Select Tour */}
  <div className="tour-selection">
    <h3>Which tour interests you?</h3>
    {tours.map(tour => (
      <TourOption
        tour={tour}
        selected={selectedTour === tour.id}
        onClick={() => setSelectedTour(tour.id)}
      />
    ))}
  </div>
  
  {/* Duration */}
  <div className="duration-selection">
    <h3>How long?</h3>
    <div className="duration-options">
      {selectedTour.durationOptions.map(hours => (
        <button
          className={duration === hours ? 'selected' : ''}
          onClick={() => setDuration(hours)}
        >
          {hours} {hours === 1 ? 'hour' : 'hours'}
          <span>£{calculatePrice(hours)}</span>
        </button>
      ))}
    </div>
  </div>
</div>
```

#### Step 2: Party Size & Meeting Point

```tsx
<div className="booking-step-2">
  <h2>Tour Details</h2>
  
  {/* Party Size */}
  <div className="party-size">
    <label>Number of people</label>
    <div className="counter">
      <button onClick={() => setPartySize(Math.max(1, partySize - 1))}>-</button>
      <span>{partySize}</span>
      <button onClick={() => setPartySize(Math.min(tour.capacity, partySize + 1))}>+</button>
    </div>
    <span className="capacity">Max {tour.capacity} people</span>
  </div>
  
  {/* Meeting Point */}
  <div className="meeting-point">
    <label>Where should {guide.firstName} meet you?</label>
    
    {/* Suggested locations */}
    <div className="suggestions">
      <button onClick={() => selectMeetingPoint(KINGS_COLLEGE)}>
        📍 King's College Main Gate
      </button>
      <button onClick={() => selectMeetingPoint(TRAIN_STATION)}>
        🚂 Cambridge Railway Station
      </button>
      <button onClick={() => selectMeetingPoint(CURRENT_LOCATION)}>
        📱 My Current Location
      </button>
    </div>
    
    {/* Or search */}
    <input
      type="text"
      placeholder="Search for a location..."
      onChange={searchLocations}
    />
    
    {/* Map */}
    <GoogleMap
      center={meetingPoint}
      zoom={15}
    >
      <Marker position={meetingPoint} draggable />
    </GoogleMap>
  </div>
  
  {/* Special Requests */}
  <div className="special-requests">
    <label>Any special requests? (optional)</label>
    <textarea
      placeholder="E.g., I'm interested in architecture, Can we visit a specific college..."
      value={customRequest}
      onChange={e => setCustomRequest(e.target.value)}
    />
  </div>
</div>
```

#### Step 3: Review & Payment

```tsx
<div className="booking-step-3">
  <h2>Confirm & Pay</h2>
  
  {/* Booking Summary */}
  <div className="summary-card">
    <h3>Your Tour</h3>
    
    <div className="summary-row">
      <img src={guide.profilePhoto} />
      <div>
        <strong>{guide.firstName} {guide.lastName}</strong>
        <p>{tour.title}</p>
      </div>
    </div>
    
    <Divider />
    
    <SummaryItem icon="📅" label="Date" value={formatDate(scheduledStart)} />
    <SummaryItem icon="⏰" label="Time" value={formatTime(scheduledStart)} />
    <SummaryItem icon="⏱️" label="Duration" value={`${duration} hours`} />
    <SummaryItem icon="👥" label="Party size" value={`${partySize} people`} />
    <SummaryItem icon="📍" label="Meeting point" value={meetingPoint.address} />
    
    <Divider />
    
    {/* Price Breakdown */}
    <PriceRow label={`£${guide.hourlyRate} × ${duration} hours`} amount={basePrice} />
    {partySize > 1 && (
      <PriceRow label={`Additional person (×${partySize - 1})`} amount={additionalCost} />
    )}
    <PriceRow label="Platform fee" amount={0} strikethrough tooltip="Free for now!" />
    
    <Divider />
    
    <PriceRow label="Total" amount={totalPrice} bold large />
  </div>
  
  {/* Payment Method */}
  <div className="payment-section">
    <h3>Payment Method</h3>
    
    <div className="payment-options">
      <PaymentOption
        icon="💳"
        label="Credit / Debit Card"
        selected={paymentMethod === 'CARD'}
        onClick={() => setPaymentMethod('CARD')}
      />
      <PaymentOption
        icon="🍎"
        label="Apple Pay"
        selected={paymentMethod === 'APPLE_PAY'}
        onClick={() => setPaymentMethod('APPLE_PAY')}
      />
      <PaymentOption
        icon="💚"
        label="WeChat Pay"
        selected={paymentMethod === 'WECHAT'}
        onClick={() => setPaymentMethod('WECHAT')}
      />
      <PaymentOption
        icon="💙"
        label="Alipay"
        selected={paymentMethod === 'ALIPAY'}
        onClick={() => setPaymentMethod('ALIPAY')}
      />
    </div>
    
    {/* Card Form (if card selected) */}
    {paymentMethod === 'CARD' && (
      <div className="card-form">
        <Input label="Card number" placeholder="1234 5678 9012 3456" />
        <div className="row">
          <Input label="Expiry" placeholder="MM/YY" />
          <Input label="CVV" placeholder="123" />
        </div>
        <Input label="Cardholder name" placeholder="John Smith" />
      </div>
    )}
  </div>
  
  {/* Cancellation Policy */}
  <div className="policy-notice">
    <h4>Cancellation Policy</h4>
    <ul>
      <li>Free cancellation up to 24 hours before tour</li>
      <li>50% refund 12-24 hours before</li>
      <li>No refund less than 12 hours before</li>
    </ul>
  </div>
  
  {/* Final CTA */}
  <button
    className="confirm-booking-button"
    onClick={handleConfirmBooking}
  >
    Confirm & Pay £{totalPrice}
  </button>
  
  <p className="terms">
    By confirming, you agree to our Terms of Service and Privacy Policy
  </p>
</div>
```

#### Step 4: Booking Confirmed!

```tsx
<div className="booking-confirmed">
  <motion.div
    initial={{ scale: 0 }}
    animate={{ scale: 1 }}
    className="success-icon"
  >
    ✅
  </motion.div>
  
  <h1>Booking Confirmed!</h1>
  <p>You're all set for your tour with {guide.firstName}</p>
  
  {/* Booking Details Card */}
  <div className="confirmation-card">
    <div className="guide-info">
      <img src={guide.profilePhoto} />
      <div>
        <strong>{guide.firstName} {guide.lastName}</strong>
        <p>⭐ {guide.rating} • {guide.totalReviews} reviews</p>
      </div>
    </div>
    
    <Divider />
    
    <InfoRow icon="📅" label="Date" value={formatDate(scheduledStart)} />
    <InfoRow icon="⏰" label="Time" value={formatTime(scheduledStart)} />
    <InfoRow icon="📍" label="Meeting Point" value={meetingPoint.address} />
    <InfoRow icon="🎫" label="Booking ID" value={bookingId} />
  </div>
  
  {/* Next Steps */}
  <div className="next-steps">
    <h3>What happens next?</h3>
    <Step number="1" text={`${guide.firstName} will confirm and send a message`} />
    <Step number="2" text="You'll receive reminders before your tour" />
    <Step number="3" text="Meet at the location and start exploring!" />
  </div>
  
  {/* Actions */}
  <div className="actions">
    <button onClick={() => navigate(`/bookings/${bookingId}`)}>
      View Booking Details
    </button>
    <button className="secondary" onClick={() => openChat(guide.id)}>
      Message {guide.firstName}
    </button>
  </div>
  
  {/* Add to Calendar */}
  <button className="add-calendar">
    📅 Add to Calendar
  </button>
</div>
```

**Demo Behavior:**
- Simulate "processing payment" with a 2-second loading spinner
- Show success animation
- Store booking in local state
- Navigate to booking details after 3 seconds (or on button click)

---

### 🎧 Feature 5: Audio Tour Experience (THE MAGIC!)

**This is your WOW feature for investors - make it SPECTACULAR**

#### Layout During Active Tour

```
┌────────────────────────────────────────────┐
│  [End Tour]              [☰ Menu]          │
├────────────────────────────────────────────┤
│                                             │
│           FULL SCREEN MAP                   │
│         with your location                  │
│         + audio waypoint markers            │
│                                             │
│  ┌──────────────────────────────────────┐ │
│  │  Audio Player (bottom overlay)        │ │
│  │  🔊 King's College Chapel             │ │
│  │  [Progress bar]  2:34 / 3:45          │ │
│  │  ⏮️ ⏯️ ⏭️  🔈 [Language: EN ▼]      │ │
│  └──────────────────────────────────────┘ │
└────────────────────────────────────────────┘
```

#### Implementation

```tsx
const AudioTourExperience: React.FC<{ booking: Booking }> = ({ booking }) => {
  const [currentPosition, setCurrentPosition] = useState<LatLng | null>(null);
  const [triggeredWaypoints, setTriggeredWaypoints] = useState<Set<string>>(new Set());
  const [currentWaypoint, setCurrentWaypoint] = useState<AudioWaypoint | null>(null);
  const [isPlaying, setIsPlaying] = useState(false);
  const [audioProgress, setAudioProgress] = useState(0);
  const [selectedLanguage, setSelectedLanguage] = useState('en');
  
  // Simulate GPS movement for demo
  useEffect(() => {
    // In real app: use navigator.geolocation.watchPosition
    // For demo: simulate movement along punting route
    const simulatedPath = [
      { lat: 52.2013, lng: 0.1172 }, // Start
      { lat: 52.2015, lng: 0.1170 },
      { lat: 52.2018, lng: 0.1165 },
      { lat: 52.2020, lng: 0.1147 }, // Mathematical Bridge
      { lat: 52.2025, lng: 0.1150 },
      // ... more points
    ];
    
    let step = 0;
    const interval = setInterval(() => {
      if (step < simulatedPath.length) {
        setCurrentPosition(simulatedPath[step]);
        step++;
      }
    }, 2000); // Move every 2 seconds
    
    return () => clearInterval(interval);
  }, []);
  
  // Check for nearby waypoints
  useEffect(() => {
    if (!currentPosition) return;
    
    waypoints.forEach(waypoint => {
      if (triggeredWaypoints.has(waypoint.id)) return;
      
      const distance = calculateDistance(
        currentPosition.lat,
        currentPosition.lng,
        waypoint.latitude,
        waypoint.longitude
      );
      
      if (distance <= waypoint.triggerRadius) {
        triggerWaypoint(waypoint);
      }
    });
  }, [currentPosition]);
  
  const triggerWaypoint = (waypoint: AudioWaypoint) => {
    // Mark as triggered
    setTriggeredWaypoints(prev => new Set(prev).add(waypoint.id));
    
    // Show notification
    showNotification({
      title: `📍 ${waypoint.title}`,
      body: 'Tap to hear the story',
      onClick: () => playAudio(waypoint)
    });
    
    // Auto-play if enabled
    if (waypoint.autoPlay) {
      playAudio(waypoint);
    }
  };
  
  const playAudio = (waypoint: AudioWaypoint) => {
    setCurrentWaypoint(waypoint);
    setIsPlaying(true);
    
    // For demo: simulate audio playback
    // In real app: use Howler.js or HTML5 Audio
    let progress = 0;
    const interval = setInterval(() => {
      progress += 1;
      setAudioProgress((progress / waypoint.duration) * 100);
      
      if (progress >= waypoint.duration) {
        clearInterval(interval);
        setIsPlaying(false);
        setCurrentWaypoint(null);
        setAudioProgress(0);
      }
    }, 1000);
  };
  
  return (
    <div className="audio-tour-container">
      {/* Map */}
      <GoogleMap
        center={currentPosition || DEFAULT_CENTER}
        zoom={16}
        mapContainerStyle={{ width: '100%', height: '100%' }}
        options={{
          disableDefaultUI: true,
          zoomControl: false,
          mapTypeControl: false,
          streetViewControl: false,
          fullscreenControl: false
        }}
      >
        {/* User location */}
        {currentPosition && (
          <Marker
            position={currentPosition}
            icon={{
              url: '/user-location-marker.png',
              scaledSize: new google.maps.Size(30, 30)
            }}
            animation={google.maps.Animation.BOUNCE}
          />
        )}
        
        {/* Waypoint markers */}
        {waypoints.map(waypoint => (
          <Marker
            key={waypoint.id}
            position={{ lat: waypoint.latitude, lng: waypoint.longitude }}
            icon={{
              url: triggeredWaypoints.has(waypoint.id)
                ? '/waypoint-completed.png'
                : currentWaypoint?.id === waypoint.id
                ? '/waypoint-active.png'
                : '/waypoint-pending.png',
              scaledSize: new google.maps.Size(40, 40)
            }}
            label={{
              text: waypoint.orderIndex.toString(),
              color: 'white',
              fontSize: '14px',
              fontWeight: 'bold'
            }}
            onClick={() => showWaypointDetail(waypoint)}
          />
        ))}
        
        {/* Route polyline */}
        <Polyline
          path={routePath}
          options={{
            strokeColor: '#00B4D8',
            strokeOpacity: 0.7,
            strokeWeight: 4
          }}
        />
        
        {/* Trigger radius circles (for demo visualization) */}
        {waypoints.map(waypoint => (
          <Circle
            key={`circle-${waypoint.id}`}
            center={{ lat: waypoint.latitude, lng: waypoint.longitude }}
            radius={waypoint.triggerRadius}
            options={{
              fillColor: '#00B4D8',
              fillOpacity: 0.1,
              strokeColor: '#00B4D8',
              strokeOpacity: 0.3,
              strokeWeight: 1
            }}
          />
        ))}
      </GoogleMap>
      
      {/* Audio Player Overlay */}
      {currentWaypoint && (
        <motion.div
          className="audio-player"
          initial={{ y: 100, opacity: 0 }}
          animate={{ y: 0, opacity: 1 }}
        >
          <div className="player-header">
            <span className="waypoint-number">
              {currentWaypoint.orderIndex}
            </span>
            <div className="player-info">
              <h4>{currentWaypoint.title}</h4>
              <p>{currentWaypoint.description.substring(0, 60)}...</p>
            </div>
            <button onClick={() => setCurrentWaypoint(null)}>✕</button>
          </div>
          
          <div className="player-progress">
            <div className="progress-bar">
              <div 
                className="progress-fill" 
                style={{ width: `${audioProgress}%` }}
              />
            </div>
            <div className="time">
              <span>{formatTime(audioProgress * currentWaypoint.duration / 100)}</span>
              <span>{formatTime(currentWaypoint.duration)}</span>
            </div>
          </div>
          
          <div className="player-controls">
            <button className="control-btn" onClick={previousWaypoint}>
              ⏮️
            </button>
            <button 
              className="control-btn play-pause"
              onClick={() => setIsPlaying(!isPlaying)}
            >
              {isPlaying ? '⏸️' : '▶️'}
            </button>
            <button className="control-btn" onClick={nextWaypoint}>
              ⏭️
            </button>
            
            <select
              className="language-select"
              value={selectedLanguage}
              onChange={e => setSelectedLanguage(e.target.value)}
            >
              <option value="en">🇬🇧 English</option>
              <option value="zh">🇨🇳 中文</option>
              <option value="es">🇪🇸 Español</option>
              <option value="fr">🇫🇷 Français</option>
              <option value="de">🇩🇪 Deutsch</option>
              <option value="ja">🇯🇵 日本語</option>
              <option value="ko">🇰🇷 한국어</option>
              <option value="ar">🇸🇦 العربية</option>
            </select>
          </div>
          
          {/* Waypoint Details (expandable) */}
          {showDetails && (
            <div className="waypoint-details">
              <img src={currentWaypoint.photos[0]} alt={currentWaypoint.title} />
              
              <div className="fun-facts">
                <h5>💡 Fun Facts</h5>
                <ul>
                  {currentWaypoint.funFacts.map(fact => (
                    <li key={fact}>{fact}</li>
                  ))}
                </ul>
              </div>
            </div>
          )}
        </motion.div>
      )}
      
      {/* Waypoints List (side panel or bottom sheet) */}
      <div className="waypoints-list">
        <h3>Tour Stops ({triggeredWaypoints.size}/{waypoints.length})</h3>
        {waypoints.map(waypoint => (
          <WaypointListItem
            key={waypoint.id}
            waypoint={waypoint}
            triggered={triggeredWaypoints.has(waypoint.id)}
            active={currentWaypoint?.id === waypoint.id}
            onClick={() => playAudio(waypoint)}
          />
        ))}
      </div>
      
      {/* Tour Controls */}
      <div className="tour-controls">
        <button className="end-tour" onClick={handleEndTour}>
          End Tour
        </button>
        <button className="sos" onClick={handleSOS}>
          🆘 Emergency
        </button>
      </div>
    </div>
  );
};
```

#### Waypoint Notification Component

```tsx
const WaypointNotification: React.FC<{ waypoint: AudioWaypoint }> = ({ waypoint }) => (
  <motion.div
    className="waypoint-notification"
    initial={{ y: -100, opacity: 0 }}
    animate={{ y: 0, opacity: 1 }}
    exit={{ y: -100, opacity: 0 }}
  >
    <div className="notification-icon">📍</div>
    <div className="notification-content">
      <strong>{waypoint.title}</strong>
      <p>Tap to hear the story</p>
    </div>
    <button onClick={playAudio}>▶️</button>
  </motion.div>
);
```

**Demo Behaviors:**
1. Simulate GPS movement along punting route
2. When "entering" waypoint radius, show notification
3. Auto-play audio (simulate with progress bar)
4. Show "speaking" animation while playing
5. Allow language switching (just changes UI, doesn't reload audio)
6. Mark completed waypoints with checkmark icon

---

### 📱 Feature 6: Live Tracking (Tourist View)

**What tourists see during an active tour**

```tsx
const TouristLiveTracking: React.FC<{ booking: Booking }> = ({ booking }) => {
  const [guideLocation, setGuideLocation] = useState<LatLng | null>(null);
  const [routePath, setRoutePath] = useState<LatLng[]>([]);
  const [tourStartTime, setTourStartTime] = useState<Date | null>(null);
  const [elapsedTime, setElapsedTime] = useState(0);
  
  // Simulate guide movement
  useEffect(() => {
    // In real app: WebSocket updates from guide
    // For demo: simulate movement
    const simulatedMovement = setInterval(() => {
      const newLocation = getNextLocation(); // Your simulation logic
      setGuideLocation(newLocation);
      setRoutePath(prev => [...prev, newLocation]);
    }, 3000);
    
    return () => clearInterval(simulatedMovement);
  }, []);
  
  // Timer
  useEffect(() => {
    if (!tourStartTime) return;
    
    const interval = setInterval(() => {
      const elapsed = Date.now() - tourStartTime.getTime();
      setElapsedTime(elapsed);
    }, 1000);
    
    return () => clearInterval(interval);
  }, [tourStartTime]);
  
  return (
    <div className="live-tracking">
      {/* Header */}
      <div className="tracking-header">
        <div className="guide-info">
          <img src={booking.guide.profilePhoto} />
          <div>
            <strong>{booking.guide.firstName}'s Tour</strong>
            <span className="status">🟢 In Progress</span>
          </div>
        </div>
        
        <div className="tour-timer">
          <span className="elapsed">{formatDuration(elapsedTime)}</span>
          <span className="estimated">/ {booking.durationHours}h</span>
        </div>
      </div>
      
      {/* Map */}
      <GoogleMap
        center={guideLocation || DEFAULT_CENTER}
        zoom={16}
        mapContainerStyle={{ width: '100%', height: '70vh' }}
      >
        {/* Guide marker */}
        {guideLocation && (
          <Marker
            position={guideLocation}
            icon={{
              url: '/guide-marker.png',
              scaledSize: new google.maps.Size(50, 50)
            }}
            animation={google.maps.Animation.BOUNCE}
          />
        )}
        
        {/* Route traveled */}
        <Polyline
          path={routePath}
          options={{
            strokeColor: '#00B4D8',
            strokeOpacity: 0.8,
            strokeWeight: 4
          }}
        />
        
        {/* Meeting point */}
        <Marker
          position={booking.meetingPoint}
          icon={{
            url: '/meeting-point-marker.png',
            scaledSize: new google.maps.Size(40, 40)
          }}
          label="START"
        />
      </GoogleMap>
      
      {/* Bottom Actions */}
      <div className="tracking-actions">
        <button className="chat-btn" onClick={openChat}>
          💬 Message {booking.guide.firstName}
        </button>
        <button className="call-btn" onClick={initiateCall}>
          📞 Call
        </button>
        <button className="sos-btn" onClick={handleSOS}>
          🆘 Emergency
        </button>
      </div>
      
      {/* Location Info */}
      <div className="location-info">
        <InfoItem 
          icon="📍" 
          label="Guide Location" 
          value="King's College Courtyard" 
        />
        <InfoItem 
          icon="🚶" 
          label="Distance Traveled" 
          value="1.2 km" 
        />
        <InfoItem 
          icon="⏱️" 
          label="Last Updated" 
          value="5 seconds ago" 
        />
      </div>
    </div>
  );
};
```

---

### 🎤 Feature 7: Guide Dashboard

**What guides see - their command center**

#### Dashboard Overview

```tsx
const GuideDashboard: React.FC = () => {
  const [timeframe, setTimeframe] = useState<'today' | 'week' | 'month'>('week');
  
  return (
    <div className="guide-dashboard">
      {/* Header */}
      <div className="dashboard-header">
        <div className="welcome">
          <h1>Welcome back, Emma! 👋</h1>
          <p>Here's how your tours are going</p>
        </div>
        
        <div className="availability-toggle">
          <span>Available Now</span>
          <Toggle
            checked={availableNow}
            onChange={toggleAvailability}
          />
        </div>
      </div>
      
      {/* Stats Cards */}
      <div className="stats-grid">
        <StatCard
          icon="💰"
          title="Earnings This Week"
          value="£580"
          change="+12%"
          positive
        />
        <StatCard
          icon="📅"
          title="Upcoming Tours"
          value="5"
          subtitle="Next in 2 hours"
        />
        <StatCard
          icon="⭐"
          title="Average Rating"
          value="4.8"
          subtitle="34 reviews"
        />
        <StatCard
          icon="🎯"
          title="Acceptance Rate"
          value="95%"
          subtitle="Keep it up!"
        />
      </div>
      
      {/* Pending Requests */}
      {pendingBookings.length > 0 && (
        <section className="pending-requests">
          <h2>⚡ Pending Requests ({pendingBookings.length})</h2>
          <p>Respond within 2 minutes to keep your quick responder badge</p>
          
          {pendingBookings.map(booking => (
            <BookingRequestCard
              key={booking.id}
              booking={booking}
              onAccept={acceptBooking}
              onDecline={declineBooking}
            />
          ))}
        </section>
      )}
      
      {/* Upcoming Tours */}
      <section className="upcoming-tours">
        <h2>📅 Upcoming Tours</h2>
        
        {upcomingBookings.map(booking => (
          <UpcomingTourCard
            key={booking.id}
            booking={booking}
            onStart={startTour}
            onMessage={messageCustomer}
            onCancel={cancelTour}
          />
        ))}
      </section>
      
      {/* Earnings Chart */}
      <section className="earnings-chart">
        <div className="chart-header">
          <h2>💰 Earnings Overview</h2>
          <div className="timeframe-selector">
            <button
              className={timeframe === 'today' ? 'active' : ''}
              onClick={() => setTimeframe('today')}
            >
              Today
            </button>
            <button
              className={timeframe === 'week' ? 'active' : ''}
              onClick={() => setTimeframe('week')}
            >
              This Week
            </button>
            <button
              className={timeframe === 'month' ? 'active' : ''}
              onClick={() => setTimeframe('month')}
            >
              This Month
            </button>
          </div>
        </div>
        
        <EarningsChart data={earningsData[timeframe]} />
        
        <div className="earnings-summary">
          <SummaryItem label="Total Earnings" value="£2,450" />
          <SummaryItem label="Total Tours" value="32" />
          <SummaryItem label="Pending Payout" value="£580" />
          <SummaryItem label="Next Payout" value="Dec 2" />
        </div>
        
        <button className="payout-button">
          Request Instant Payout (2% fee)
        </button>
      </section>
      
      {/* Recent Reviews */}
      <section className="recent-reviews">
        <h2>⭐ Recent Reviews</h2>
        {recentReviews.map(review => (
          <ReviewCard review={review} compact />
        ))}
        <button>View All Reviews</button>
      </section>
    </div>
  );
};
```

#### Booking Request Card

```tsx
const BookingRequestCard: React.FC<{ booking: Booking }> = ({ booking }) => {
  const [timeLeft, setTimeLeft] = useState(120); // 2 minutes
  
  useEffect(() => {
    const timer = setInterval(() => {
      setTimeLeft(prev => Math.max(0, prev - 1));
    }, 1000);
    return () => clearInterval(timer);
  }, []);
  
  return (
    <div className="booking-request-card urgent">
      <div className="timer-bar">
        <div 
          className="timer-fill" 
          style={{ width: `${(timeLeft / 120) * 100}%` }}
        />
        <span>{timeLeft}s to respond</span>
      </div>
      
      <div className="request-content">
        <div className="tourist-info">
          <img src={booking.tourist.photo} />
          <div>
            <strong>{booking.touristName}</strong>
            <span>{booking.tourist.country} • New user</span>
          </div>
        </div>
        
        <div className="request-details">
          <DetailRow icon="📅" value={formatDate(booking.scheduledStart)} />
          <DetailRow icon="⏰" value={formatTime(booking.scheduledStart)} />
          <DetailRow icon="⏱️" value={`${booking.durationHours} hours`} />
          <DetailRow icon="👥" value={`${booking.partySize} people`} />
          <DetailRow icon="📍" value={booking.meetingPoint.address} />
          <DetailRow icon="💰" value={`£${booking.totalPrice} (You earn £${booking.totalPrice - booking.commission})`} />
        </div>
        
        {booking.customRequest && (
          <div className="custom-request">
            <strong>Special Request:</strong>
            <p>{booking.customRequest}</p>
          </div>
        )}
        
        <div className="actions">
          <button className="decline" onClick={() => onDecline(booking.id)}>
            ✕ Decline
          </button>
          <button className="accept" onClick={() => onAccept(booking.id)}>
            ✓ Accept Booking
          </button>
        </div>
      </div>
    </div>
  );
};
```

---

### 🏗️ Feature 8: Tour Builder (For Guides)

**Let guides create their tour offerings with audio waypoints**

```tsx
const TourBuilder: React.FC = () => {
  const [step, setStep] = useState(1);
  const [tourData, setTourData] = useState<Partial<Tour>>({});
  const [waypoints, setWaypoints] = useState<AudioWaypoint[]>([]);
  
  return (
    <div className="tour-builder">
      <h1>Create a New Tour</h1>
      
      {/* Progress Indicator */}
      <div className="progress-steps">
        <Step number={1} label="Basic Info" active={step >= 1} completed={step > 1} />
        <Step number={2} label="Pricing" active={step >= 2} completed={step > 2} />
        <Step number={3} label="Itinerary" active={step >= 3} completed={step > 3} />
        <Step number={4} label="Audio Waypoints" active={step >= 4} completed={step > 4} />
        <Step number={5} label="Photos & Preview" active={step >= 5} />
      </div>
      
      {/* Step 1: Basic Info */}
      {step === 1 && (
        <div className="builder-step">
          <Input
            label="Tour Title"
            placeholder="e.g., Hidden Cambridge Student Secrets"
            value={tourData.title}
            onChange={val => setTourData({ ...tourData, title: val })}
          />
          
          <TextArea
            label="Description"
            placeholder="Tell tourists what makes your tour special..."
            value={tourData.description}
            onChange={val => setTourData({ ...tourData, description: val })}
            rows={6}
          />
          
          <Select
            label="Tour Category"
            options={['Walking', 'Punting', 'Cycling', 'Food', 'Museum', 'Pub Crawl', 'Photography']}
            value={tourData.category}
            onChange={val => setTourData({ ...tourData, category: val })}
          />
          
          <Select
            label="Difficulty Level"
            options={['Easy', 'Moderate', 'Challenging']}
            value={tourData.difficulty}
            onChange={val => setTourData({ ...tourData, difficulty: val })}
          />
          
          <Input
            label="Maximum Group Size"
            type="number"
            value={tourData.capacity}
            onChange={val => setTourData({ ...tourData, capacity: val })}
          />
          
          <CheckboxGroup
            label="Accessibility Features"
            options={[
              'Wheelchair Accessible',
              'Family Friendly',
              'Pet Friendly',
              'Indoor Option Available'
            ]}
            value={tourData.accessibility}
            onChange={val => setTourData({ ...tourData, accessibility: val })}
          />
          
          <button onClick={() => setStep(2)}>Next: Pricing →</button>
        </div>
      )}
      
      {/* Step 2: Pricing */}
      {step === 2 && (
        <div className="builder-step">
          <h2>How do you want to price this tour?</h2>
          
          <RadioGroup
            name="pricingType"
            options={[
              { value: 'PER_HOUR', label: 'Per Hour', description: 'Charge an hourly rate' },
              { value: 'PER_PERSON', label: 'Per Person', description: 'Fixed price per tourist' },
              { value: 'FLAT_RATE', label: 'Flat Rate', description: 'One price for the whole tour' }
            ]}
            value={tourData.pricingType}
            onChange={val => setTourData({ ...tourData, pricingType: val })}
          />
          
          <Input
            label={`Base Price (${tourData.pricingType === 'PER_HOUR' ? 'per hour' : tourData.pricingType === 'PER_PERSON' ? 'per person' : 'total'})`}
            type="number"
            prefix="£"
            value={tourData.basePrice}
            onChange={val => setTourData({ ...tourData, basePrice: val })}
          />
          
          <div className="earnings-preview">
            <p>You'll earn: £{calculateEarnings(tourData.basePrice)} (after 15% platform fee)</p>
          </div>
          
          <MultiSelect
            label="Duration Options"
            subtitle="What tour lengths do you offer?"
            options={[0.5, 1, 1.5, 2, 2.5, 3, 4, 6, 8]}
            format={hours => `${hours} ${hours === 1 ? 'hour' : 'hours'}`}
            value={tourData.durationOptions}
            onChange={val => setTourData({ ...tourData, durationOptions: val })}
          />
          
          <TagInput
            label="What's Included?"
            placeholder="e.g., Museum entry, Snacks, Photos..."
            value={tourData.inclusions}
            onChange={val => setTourData({ ...tourData, inclusions: val })}
          />
          
          <TagInput
            label="What's NOT Included?"
            placeholder="e.g., Lunch, Transportation..."
            value={tourData.exclusions}
            onChange={val => setTourData({ ...tourData, exclusions: val })}
          />
          
          <div className="navigation">
            <button className="secondary" onClick={() => setStep(1)}>← Back</button>
            <button onClick={() => setStep(3)}>Next: Itinerary →</button>
          </div>
        </div>
      )}
      
      {/* Step 3: Itinerary */}
      {step === 3 && (
        <div className="builder-step">
          <h2>Plan Your Route</h2>
          <p>Add the stops on your tour in order</p>
          
          {/* Interactive Map */}
          <div className="itinerary-map">
            <GoogleMap
              center={DEFAULT_CENTER}
              zoom={14}
              onClick={addStopAtLocation}
            >
              {tourData.itinerary?.map((stop, index) => (
                <Marker
                  key={index}
                  position={{ lat: stop.location.lat, lng: stop.location.lng }}
                  label={(index + 1).toString()}
                  draggable
                  onDragEnd={e => updateStopLocation(index, e.latLng)}
                />
              ))}
              
              {tourData.itinerary?.length > 1 && (
                <Polyline
                  path={tourData.itinerary.map(s => s.location)}
                  options={{ strokeColor: '#00B4D8', strokeWeight: 3 }}
                />
              )}
            </GoogleMap>
          </div>
          
          {/* Stops List */}
          <div className="stops-list">
            {tourData.itinerary?.map((stop, index) => (
              <div key={index} className="stop-card">
                <div className="stop-number">{index + 1}</div>
                <div className="stop-content">
                  <Input
                    label="Stop Name"
                    placeholder="e.g., King's College Chapel"
                    value={stop.title}
                    onChange={val => updateStop(index, { title: val })}
                  />
                  <TextArea
                    label="Description"
                    placeholder="What will you show and talk about here?"
                    value={stop.description}
                    onChange={val => updateStop(index, { description: val })}
                  />
                  <Input
                    label="Time at this stop"
                    type="number"
                    suffix="minutes"
                    value={stop.duration}
                    onChange={val => updateStop(index, { duration: val })}
                  />
                </div>
                <button 
                  className="remove-stop"
                  onClick={() => removeStop(index)}
                >
                  🗑️
                </button>
              </div>
            ))}
            
            <button className="add-stop" onClick={addStop}>
              + Add Stop
            </button>
          </div>
          
          <div className="navigation">
            <button className="secondary" onClick={() => setStep(2)}>← Back</button>
            <button onClick={() => setStep(4)}>Next: Audio Waypoints →</button>
          </div>
        </div>
      )}
      
      {/* Step 4: Audio Waypoints */}
      {step === 4 && (
        <div className="builder-step">
          <h2>🎧 Add Audio Tour (Optional but Recommended!)</h2>
          <p>Create GPS-triggered audio that plays automatically as tourists reach each location</p>
          
          <div className="waypoint-builder">
            <GoogleMap
              center={DEFAULT_CENTER}
              zoom={15}
              onClick={e => addWaypoint(e.latLng)}
            >
              {waypoints.map(wp => (
                <React.Fragment key={wp.id}>
                  <Marker
                    position={{ lat: wp.latitude, lng: wp.longitude }}
                    label={wp.orderIndex.toString()}
                    onClick={() => selectWaypoint(wp)}
                  />
                  <Circle
                    center={{ lat: wp.latitude, lng: wp.longitude }}
                    radius={wp.triggerRadius}
                    options={{
                      fillColor: '#00B4D8',
                      fillOpacity: 0.15,
                      strokeColor: '#00B4D8',
                      strokeOpacity: 0.5
                    }}
                  />
                </React.Fragment>
              ))}
            </GoogleMap>
            
            {selectedWaypoint && (
              <div className="waypoint-editor">
                <h3>Edit Waypoint #{selectedWaypoint.orderIndex}</h3>
                
                <Input
                  label="Waypoint Title"
                  placeholder="e.g., Mathematical Bridge"
                  value={selectedWaypoint.title}
                  onChange={val => updateWaypoint({ title: val })}
                />
                
                <TextArea
                  label="Description"
                  placeholder="What's interesting about this spot?"
                  value={selectedWaypoint.description}
                  onChange={val => updateWaypoint({ description: val })}
                />
                
                <Input
                  label="Trigger Radius"
                  type="number"
                  suffix="meters"
                  value={selectedWaypoint.triggerRadius}
                  onChange={val => updateWaypoint({ triggerRadius: val })}
                  help="How close tourists need to be before audio plays"
                />
                
                <Checkbox
                  label="Auto-play when triggered"
                  checked={selectedWaypoint.autoPlay}
                  onChange={val => updateWaypoint({ autoPlay: val })}
                />
                
                {/* Audio Recording */}
                <div className="audio-section">
                  <h4>Record or Upload Audio</h4>
                  
                  <div className="language-tabs">
                    {['en', 'zh', 'es', 'fr', 'de', 'ja', 'ko', 'ar'].map(lang => (
                      <button
                        key={lang}
                        className={selectedLanguage === lang ? 'active' : ''}
                        onClick={() => setSelectedLanguage(lang)}
                      >
                        {LANGUAGE_FLAGS[lang]} {LANGUAGE_NAMES[lang]}
                      </button>
                    ))}
                  </div>
                  
                  <div className="audio-recorder">
                    <button onClick={startRecording}>
                      🎤 Record Audio
                    </button>
                    <span>or</span>
                    <button onClick={uploadAudio}>
                      📁 Upload MP3
                    </button>
                  </div>
                  
                  {selectedWaypoint.audioFiles[selectedLanguage] && (
                    <div className="audio-preview">
                      <AudioPlayer src={selectedWaypoint.audioFiles[selectedLanguage]} />
                      <button onClick={deleteAudio}>🗑️ Delete</button>
                    </div>
                  )}
                </div>
                
                <TagInput
                  label="Fun Facts"
                  placeholder="Add interesting trivia about this location"
                  value={selectedWaypoint.funFacts}
                  onChange={val => updateWaypoint({ funFacts: val })}
                />
                
                <ImageUpload
                  label="Photos"
                  value={selectedWaypoint.photos}
                  onChange={val => updateWaypoint({ photos: val })}
                  maxFiles={5}
                />
              </div>
            )}
          </div>
          
          <div className="navigation">
            <button className="secondary" onClick={() => setStep(3)}>← Back</button>
            <button onClick={() => setStep(5)}>Next: Photos & Preview →</button>
          </div>
        </div>
      )}
      
      {/* Step 5: Photos & Final Preview */}
      {step === 5 && (
        <div className="builder-step">
          <h2>📸 Add Tour Photos</h2>
          <p>Great photos help your tour stand out!</p>
          
          <ImageUpload
            value={tourData.photos}
            onChange={val => setTourData({ ...tourData, photos: val })}
            maxFiles={10}
            recommended="Upload at least 5 high-quality photos"
          />
          
          <div className="photo-tips">
            <h4>Photo Tips:</h4>
            <ul>
              <li>Include wide shots showing the scenery</li>
              <li>Add close-ups of interesting details</li>
              <li>Show happy tourists on your tours</li>
              <li>Use good lighting (golden hour is best!)</li>
            </ul>
          </div>
          
          <Divider />
          
          <h2>Preview Your Tour</h2>
          <div className="tour-preview">
            <TourCard tour={tourData} preview />
          </div>
          
          <div className="navigation">
            <button className="secondary" onClick={() => setStep(4)}>← Back</button>
            <button className="publish" onClick={publishTour}>
              ✨ Publish Tour
            </button>
          </div>
        </div>
      )}
    </div>
  );
};
```

---

### 👑 Feature 9: Admin Panel

**For Herman and team to manage the platform**

```tsx
const AdminDashboard: React.FC = () => {
  return (
    <div className="admin-dashboard">
      <h1>Admin Dashboard</h1>
      
      {/* Quick Stats */}
      <div className="admin-stats">
        <StatCard title="Pending Applications" value="3" color="orange" />
        <StatCard title="Active Guides" value="47" color="green" />
        <StatCard title="Active Tours" value="12" color="blue" />
        <StatCard title="Total Revenue" value="£45,280" color="purple" />
      </div>
      
      {/* Pending Guide Applications */}
      <section className="pending-applications">
        <h2>⏳ Pending Guide Applications</h2>
        
        {pendingGuides.map(guide => (
          <GuideApplicationCard
            key={guide.id}
            guide={guide}
            onApprove={approveGuide}
            onReject={rejectGuide}
            onRequestInfo={requestMoreInfo}
          />
        ))}
      </section>
      
      {/* Recent Bookings */}
      <section className="recent-activity">
        <h2>📊 Recent Activity</h2>
        <ActivityTable data={recentActivity} />
      </section>
      
      {/* Disputes */}
      {disputes.length > 0 && (
        <section className="disputes">
          <h2>⚠️ Active Disputes ({disputes.length})</h2>
          {disputes.map(dispute => (
            <DisputeCard
              key={dispute.id}
              dispute={dispute}
              onResolve={resolveDispute}
            />
          ))}
        </section>
      )}
    </div>
  );
};
```

---

## User Journeys to Demonstrate

Create these **pre-scripted flows** that investors can follow:

### Journey 1: Tourist Books Instant Tour
1. Land on homepage
2. Click "Find Guide Now"
3. See Emma (available now) at top of results
4. Click "Book Now"
5. Select 2-hour tour
6. Choose King's College as meeting point
7. Complete payment (demo)
8. See confirmation screen
9. Navigate to "My Bookings"

### Journey 2: Audio Tour Experience
1. Start with an active booking (punting tour)
2. Show map with waypoints marked
3. "Move" along the river (simulate GPS)
4. Trigger Mathematical Bridge waypoint
5. Audio notification pops up
6. Audio starts playing with progress bar
7. Show fun facts and photos
8. Move to next waypoint (King's College)
9. Trigger next audio
10. Complete tour

### Journey 3: Guide Creates Tour
1. Login as guide
2. Navigate to "Create Tour"
3. Fill in basic info
4. Set pricing
5. Add itinerary stops on map
6. Create 3 audio waypoints
7. Upload photos
8. Preview tour
9. Publish
10. See it appear in tour listings

### Journey 4: Coffee Chat Booking
1. Search for "Coffee Chat" category
2. Find Sophie Williams
3. Book 1-hour coffee chat
4. Select Cambridge coffee shop as location
5. Add note: "Want to learn about tech scene"
6. Complete booking
7. Show confirmation

---

## Polish & Details

### Animations to Include

**Make it feel SMOOTH:**

```tsx
// Page transitions
<motion.div
  initial={{ opacity: 0, x: 20 }}
  animate={{ opacity: 1, x: 0 }}
  exit={{ opacity: 0, x: -20 }}
  transition={{ duration: 0.3 }}
>
  {/* Page content */}
</motion.div>

// Card hover effects
<motion.div
  whileHover={{ y: -5, boxShadow: '0 20px 40px rgba(0,0,0,0.1)' }}
  transition={{ duration: 0.2 }}
>
  {/* Card */}
</motion.div>

// Success animations
<motion.div
  initial={{ scale: 0 }}
  animate={{ scale: 1 }}
  transition={{ type: 'spring', stiffness: 200 }}
>
  ✅
</motion.div>

// Loading states
<motion.div
  animate={{ rotate: 360 }}
  transition={{ duration: 1, repeat: Infinity, ease: 'linear' }}
>
  ⚡
</motion.div>
```

### Loading States

**Never show blank screens:**

```tsx
// Skeleton loaders
<div className="guide-card-skeleton">
  <div className="skeleton skeleton-photo" />
  <div className="skeleton skeleton-text" />
  <div className="skeleton skeleton-text short" />
</div>

// Shimmer effect
@keyframes shimmer {
  0% { background-position: -1000px 0; }
  100% { background-position: 1000px 0; }
}

.skeleton {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 1000px 100%;
  animation: shimmer 2s infinite;
}
```

### Empty States

**Make empty screens friendly:**

```tsx
<div className="empty-state">
  <div className="empty-icon">📭</div>
  <h3>No bookings yet</h3>
  <p>Start exploring Cambridge with a local guide!</p>
  <button onClick={goToSearch}>Find a Guide</button>
</div>
```

### Error States

```tsx
<div className="error-state">
  <div className="error-icon">😕</div>
  <h3>Something went wrong</h3>
  <p>We couldn't load the guides. Please try again.</p>
  <button onClick={retry}>Retry</button>
</div>
```

### Micro-interactions

- Button ripple effects
- Checkbox animations
- Toggle switches
- Progress bars
- Notifications slide in from top
- Modals fade in with backdrop
- Tooltips on hover
- Badge pulses when new

---

## Testing Checklist

Before calling the demo "done", test:

### Functionality
- [ ] All buttons do something (even if just console.log)
- [ ] All forms have validation
- [ ] All navigation works
- [ ] No broken images
- [ ] All demo data displays correctly
- [ ] Booking flow works start to finish
- [ ] Audio tour simulation works
- [ ] Map shows correctly
- [ ] Filters actually filter results

### Polish
- [ ] Smooth animations throughout
- [ ] No layout shifts
- [ ] Loading states for everything
- [ ] Empty states for all sections
- [ ] Error states gracefully handled
- [ ] Hover effects on interactive elements
- [ ] Consistent spacing
- [ ] Mobile responsive (test on phone screen size)

### Investor-Ready
- [ ] No Lorem Ipsum text
- [ ] No [TODO] or [WIP] visible
- [ ] Professional photos
- [ ] Realistic data (names, prices, reviews)
- [ ] No console errors
- [ ] Fast loading (< 3 seconds)
- [ ] Impressive "wow" moments work
- [ ] Can follow all user journeys smoothly

---

## Final Deliverable

### What to Provide

1. **Live Demo URL**
   - Deploy to Netlify or Vercel
   - Provide link: `https://explorepro-demo.netlify.app`

2. **Demo Video** (2-3 minutes)
   - Screen recording showing key features
   - Voice narration explaining what's happening
   - Focus on wow moments (audio tour, live tracking)

3. **Demo Script** (PDF)
   - Step-by-step guide for investors to follow
   - Include login credentials if needed
   - Highlight what makes each feature special

4. **Source Code** (GitHub)
   - Clean, commented code
   - README with setup instructions
   - All demo data in organized files

---

## Questions?

If anything is unclear:
1. Check the ExplorePro Developer Specification document
2. Look at the meeting transcript for context
3. Ask specific questions about features

**Remember:** This demo needs to WOW investors. Every detail matters. Every animation matters. Every interaction should feel magical.

Good luck! 🚀

---

**END OF INSTRUCTIONS**
