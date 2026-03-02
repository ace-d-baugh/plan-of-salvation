Product Requirements Document: Plan of Salvation Interactive Website
1. Executive Summary
1.1 Overview
An interactive, scroll-based educational website that visualizes The Church of Jesus Christ of Latter-day Saints' doctrine of the Plan of Salvation. The experience guides users through pre-mortal, mortal, and post-mortal existence using engaging side-scrolling mechanics and a semi-3D character that progresses through key doctrinal waypoints.
1.2 Target Audience

Primary: Missionaries teaching the fourth discussion
Secondary: Investigators learning about Church doctrine
Tertiary: Members seeking to deepen understanding or share teachings

1.3 Key Objectives

Create an engaging, memorable way to understand the Plan of Salvation
Provide interactive scripture study alongside visual learning
Enable easy sharing and accessibility across devices
Support missionary work with a modern digital tool


2. Product Vision
2.1 User Experience Vision
Users embark on a spiritual journey, scrolling horizontally through existence itself. A character representing humanity moves fluidly between stages of existence, with each scroll revealing new doctrine, scripture, and understanding. The experience feels contemplative yet dynamic, educational yet inspiring.
2.2 Design Philosophy

Reverent yet Modern: Respectful of sacred subject matter while using contemporary web design
Progressive Disclosure: Information revealed gradually to avoid overwhelming users
Accessibility First: Usable by all ages and technical skill levels
Scripture-Centered: Scriptural references anchor each doctrinal point


3. Functional Requirements
3.1 Core Navigation
3.1.1 Scroll-Based Progression

Horizontal scrolling (left/right) advances or reverses through the plan
Smooth, eased transitions between waypoints
Scroll via mouse wheel, trackpad, arrow keys, or touch gestures
Auto-snap to waypoints for clear delineation of stages
Progress indicator showing current position in the plan

3.1.2 Alternative Navigation

Click/tap on waypoint markers to jump directly to that stage
"Previous" and "Next" navigation buttons
Full keyboard navigation support (arrow keys, Tab)
Mobile-friendly swipe gestures

3.2 Character System
3.2.1 Visual Design

Semi-3D character (CSS 3D transforms or isometric illustration)
Gender-neutral or togglable male/female representation
Simple, reverent design that doesn't distract from content
Smooth animation between waypoints

3.2.2 Character Animation

Walking/floating animation during transitions
Idle animation when stopped at waypoints
Direction-aware (faces direction of travel)
Responsive to scroll speed (faster scroll = faster movement)

3.3 Waypoint System
3.3.1 Pre-Mortal Existence
Waypoint 1: Pre-Mortal Life

Description: Life with Heavenly Father before birth
Key concepts: Spirit children, agency, learning
Scripture references: Jeremiah 1:5, Abraham 3:22-23

Waypoint 2: The Council in Heaven

Description: Presentation of the Plan
Key concepts: Jesus Christ's role, Satan's rebellion, War in Heaven
Scripture references: Moses 4:1-4, Abraham 3:24-28, Revelation 12:7-9

3.3.2 Mortal Existence
Waypoint 3: Birth/Veil

Description: Entering mortality, forgetting pre-mortal life
Key concepts: Veil of forgetfulness, faith, purpose of life
Scripture references: 2 Nephi 2:25, Moses 5:11

Waypoint 4: Mortal Life

Description: Time to learn, grow, and choose
Key concepts: Agency, commandments, families, ordinances
Scripture references: 2 Nephi 2:27, Alma 34:32-34, Abraham 3:25

Waypoint 5: Physical Death

Description: Separation of body and spirit
Key concepts: Death is part of the plan, not the end
Scripture references: Alma 40:11-14, Ecclesiastes 12:7

3.3.3 Post-Mortal Existence
Waypoint 6: Spirit World

Description: Paradise and Spirit Prison
Key concepts: Continued learning, missionary work, waiting for resurrection
Scripture references: Alma 40:11-14, 1 Peter 3:18-20, D&C 138

Waypoint 7: Resurrection

Description: Reuniting of body and spirit
Key concepts: Christ's Atonement makes resurrection possible, universal gift
Scripture references: Alma 11:43-45, 1 Corinthians 15:20-22

Waypoint 8: Judgment

Description: Standing before God
Key concepts: Judged by works and desires of heart
Scripture references: Revelation 20:12, Alma 41:3-7, D&C 137:9

Waypoint 9: Kingdoms of Glory

Description: Celestial, Terrestrial, Telestial kingdoms
Key concepts: Degrees of glory, eternal families, becoming like God
Scripture references: D&C 76, 1 Corinthians 15:40-42

3.3.4 Central Element
The Atonement of Jesus Christ (Present throughout)

Visual representation: Cross, light, or symbolic element visible at all stages
Description: Central to the entire plan
Key concepts: Enables resurrection, forgiveness, exaltation
Scripture references: John 3:16, 2 Nephi 2:6-8, Alma 7:11-13

3.4 Dialog/Information System
3.4.1 Dialog Box Design

Appears when character reaches waypoint
Clean, readable typography
Semi-transparent background for depth
Close button for dismissal
Auto-appear on arrival, optional auto-dismiss on scroll away

3.4.2 Content Structure
Each dialog contains:

Title: Name of the waypoint stage
Main Description: 2-4 sentences explaining the concept
Key Doctrines: Bullet points of core teachings
Scripture References: Clickable references that expand to show verse text
Learn More: Optional link to Gospel Library or ChurchofJesusChrist.org

3.4.3 Scripture Integration

Scripture references are interactive (click/tap to expand)
Expanded scriptures show full verse text
Option to toggle between collapsed and expanded view
Links to external scripture resources (Gospel Library app, ChurchofJesusChrist.org)

3.5 Visual Design Elements
3.5.1 Background Layers

Parallax scrolling background for depth
Different visual themes for each major phase:

Pre-mortal: Celestial, heavenly, light-filled
Mortal: Earthly, realistic, with challenges depicted
Post-mortal: Peaceful, glorious, progressive brightness



3.5.2 Path/Road Design

Visual path or road that character travels on
Path changes appearance through different phases
Waypoint markers clearly visible on path
Optional: Path shows "trial" sections during mortal life

3.5.3 Atmospheric Effects

Subtle particle effects (stars, light rays)
Ambient animations (clouds, water, light)
Smooth color transitions between phases
Atmospheric perspective for depth


4. Technical Requirements
4.1 Technology Stack

Frontend Framework: React or Vue.js for component management
Scroll Library: GSAP ScrollTrigger or Locomotive Scroll
Animation: GSAP, Framer Motion, or CSS animations
3D Effects: Three.js (lightweight) or CSS 3D transforms
Styling: Tailwind CSS or styled-components

4.2 Performance Requirements

Initial load time: < 3 seconds on 4G connection
Smooth 60fps scrolling and animations
Responsive on devices from mobile to desktop
Optimized asset loading (lazy loading, compressed images)
Minimal JavaScript bundle size

4.3 Browser Support

Modern browsers (Chrome, Firefox, Safari, Edge - latest 2 versions)
Mobile browsers (iOS Safari, Chrome Mobile)
Graceful degradation for older browsers

4.4 Accessibility Requirements

WCAG 2.1 AA compliance
Screen reader compatible
Keyboard navigation fully supported
High contrast mode support
Adjustable text sizes
Alternative navigation for users who cannot scroll smoothly

4.5 Responsive Design

Mobile-first approach
Breakpoints: Mobile (< 640px), Tablet (640-1024px), Desktop (> 1024px)
Touch-optimized for mobile/tablet
Vertical scrolling option for mobile if horizontal is difficult


5. Content Requirements
5.1 Scripture Selection Criteria

Doctrinally accurate and approved sources
Mix of Bible, Book of Mormon, Doctrine & Covenants, Pearl of Great Price
Clear, accessible verses (avoid overly complex passages)
Diverse representation across standard works

5.2 Doctrinal Review

Content reviewed by appropriate Church authorities or representatives
Alignment with current Church teachings and materials
Reference to official Church resources (Gospel Library, Come Follow Me)

5.3 Language Support

Phase 1: English
Future: Spanish, Portuguese, French (most common mission languages)

5.4 Tone and Voice

Reverent and respectful
Clear and educational
Welcoming to investigators
Doctrinally precise but accessible


6. User Flows
6.1 First-Time User

Lands on introduction screen explaining how to navigate
Clicks "Begin Journey" or starts scrolling
Character begins at Pre-Mortal Life waypoint
Dialog appears with first teaching
User scrolls/clicks to progress through plan
Encounters each waypoint sequentially
Reaches final waypoint with call-to-action
Option to replay, share, or learn more

6.2 Returning User

Option to resume from last position or start over
Quick navigation to specific waypoints
Progress tracked (if user opts in)

6.3 Missionary Use Case

Missionary opens site with investigator
Navigates to specific teaching point
Reads dialog together
Explores scripture references
Uses as visual aid during discussion
Shares link for investigator to review later


7. Features by Priority
7.1 MVP (Phase 1)

Core scrolling functionality
9 waypoints with text and scriptures
Semi-3D character with basic animation
Desktop and mobile responsive
English language only
Basic parallax background

7.2 Phase 2 Enhancements

Audio narration option
Multiple language support
Printable PDF summary
Share functionality (social media, email)
Bookmarking specific waypoints
Enhanced character customization

7.3 Phase 3 Future Features

Multiple teaching plans (various Church discussions)
Customizable paths for different audiences
Study guide and discussion questions
Integration with Gospel Library app
Offline PWA capability
Analytics for missionaries (usage insights)


8. Design Specifications
8.1 Color Palette

Pre-mortal: Soft blues, whites, golds (celestial feel)
Mortal: Earth tones, greens, browns (grounded, realistic)
Post-mortal: Progressive brightening, whites, golds, pure colors
Accent: Church-appropriate gold or blue for highlights
Text: High contrast for readability

8.2 Typography

Headings: Serif font for reverent, traditional feel
Body: Sans-serif for digital readability
Scriptures: Serif or distinctive font to differentiate
Font sizes: Mobile 16px base, Desktop 18px base

8.3 Spacing and Layout

Generous white space for breathing room
Consistent padding/margins throughout
Dialog boxes max-width 600px for readability
Waypoint spacing allows focus on one at a time

8.4 Animation Timing

Scroll transitions: 0.6-1.2s ease-in-out
Character movement: Synchronized with scroll
Dialog appearance: 0.3s fade-in
Hover effects: 0.2s


9. Success Metrics
9.1 Engagement Metrics

Average time on site
Completion rate (reaching final waypoint)
Scripture expansion rate
Return visitor rate
Bounce rate

9.2 Educational Metrics

Waypoints visited per session
Scripture references clicked
External resource clicks
Share rate

9.3 Technical Metrics

Page load time
Animation frame rate
Error rate
Browser/device distribution


10. Launch Strategy
10.1 Beta Testing

Internal testing with Church education team
Beta with select missionaries in the field
Feedback collection and iteration
Accessibility audit

10.2 Soft Launch

Limited release to missionary training centers
Gather usage data and feedback
Monitor technical performance
Make adjustments based on real-world use

10.3 Full Launch

Announcement through Church channels
Missionary training materials updated
Social media promotion
Integration with missionary.ChurchofJesusChrist.org


11. Maintenance and Support
11.1 Content Updates

Quarterly review of doctrinal accuracy
Scripture reference updates as needed
Alignment with Come Follow Me curriculum

11.2 Technical Maintenance

Regular browser compatibility testing
Performance optimization
Security updates
Bug fixes and improvements

11.3 User Support

FAQ section
Contact form for feedback
Technical support for common issues


12. Legal and Compliance
12.1 Copyright and Permissions

Proper attribution for all scripture references
Permission for use of Church materials
Copyright notice and terms of use
Privacy policy (if collecting any data)

12.2 Data Privacy

No personal data collection in MVP
Cookie consent if analytics added
Compliance with children's privacy laws (COPPA)

12.3 Accessibility Compliance

WCAG 2.1 AA standard compliance
Regular accessibility audits
User testing with assistive technologies


13. Dependencies and Risks
13.1 Dependencies

Church approval and doctrinal review
Scripture text licensing
Hosting infrastructure
Third-party libraries and APIs

13.2 Risks and Mitigation
RiskImpactMitigationDoctrinal inaccuracyHighRigorous review process, official sourcesPoor performance on mobileMediumMobile-first development, extensive testingBrowser compatibility issuesMediumProgressive enhancement, thorough testingAccessibility barriersHighWCAG compliance from start, user testingLow adoptionMediumMissionary training, clear value proposition

14. Timeline Estimate
Phase 1: MVP (12-16 weeks)

Weeks 1-2: Design mockups and prototypes
Weeks 3-4: Doctrinal content finalization and review
Weeks 5-10: Core development (scroll, waypoints, character)
Weeks 11-12: Scripture integration and testing
Weeks 13-14: Beta testing and iteration
Weeks 15-16: Launch preparation and deployment

Phase 2: Enhancements (8-12 weeks post-launch)
Phase 3: Future Features (Ongoing)

15. Appendices
Appendix A: Reference Materials

Fourth Missionary Discussion materials
Gospel Library Plan of Salvation resources
Church-produced videos and graphics
Preach My Gospel references

Appendix B: Competitive Analysis

Existing Plan of Salvation graphics and tools
Other Church educational websites
Interactive scripture study tools

Appendix C: User Research

Interviews with missionaries
Investigator feedback
Usability testing results

Appendix D: Technical Architecture

System architecture diagram
Data flow diagrams
API specifications (if applicable)


Document Control
Version: 1.0
Last Updated: March 2, 2026
Document Owner: [Product Manager Name]
Stakeholders: Missionary Department, Church Educational System, Web Development Team
Review Cycle: Monthly during development, Quarterly post-launch