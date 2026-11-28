# Editable Therapist Portfolio Content — Template 2

This guide lists the content a dashboard should expose for the Colima-inspired therapist site in this project. The current content is mostly defined in `src/main.jsx`; image fields are grouped in the `images` object near the top of that file. A dashboard integration should move the editable values into a configuration/content object and render components from that object.

## Site identity and navigation

| Field | Type | Current location | Notes |
|---|---|---|---|
| Therapist/practice name | Text | `Header()` and `Footer()` | Currently “Your Name”. Use one shared value for the wordmark and footer. |
| About link label and URL | Text + URL | `Header()` links | Currently About → `/about`. |
| Approach link label and URL | Text + URL | `Header()` links | Currently Approach → `/our-instructors`. |
| Services link label and URL | Text + URL | `Header()` links | Currently Services → `/classes`. |
| Location link label and URL | Text + URL | `Header()` links | Currently Location → `/location`. |
| Resources link label and URL | Text + URL | `Header()` links | Currently Resources → `/blog`. |
| Header booking CTA label and URL | Text + URL | `Header()` | Currently Book a Consultation → `/book-a-class`. |

## Homepage hero

| Field | Type | Current location | Notes |
|---|---|---|---|
| Hero background image | Image | `images.hero` | Currently `public/images/teleconsultation.png`; also used on the consultation page. |
| Image description | Text | `alt` on `.home-hero` image | Describe the image accurately. |
| Eyebrow | Text | `.hero-message` in `Home()` | Currently “Therapy · Your City / Online”. |
| Main headline | Text | `.hero-message h1` in `Home()` | Main homepage title. Line breaks and emphasis can be configured separately if needed. |
| Supporting statement | Text | `.hero-message` in `Home()` | Short practice introduction. |
| Hero CTA label and destination | Text + URL | `.hero-message` in `Home()` | Currently links to `/book-a-class`. |
| Scroll cue label and target | Text + section ID | `.scroll-cue` in `Home()` | Currently scrolls to `#support`. |

## Homepage support cards

The `support` array in `src/main.jsx` renders the two large image cards on the homepage.

| Field | Type | Notes |
|---|---|---|
| Card number | Number or automatic | Currently `01`, `02`. Can be generated from list order. |
| Card label | Text | Currently “Area of support”. |
| Support area title | Text, repeatable | Examples in the starter copy include anxiety/overwhelm and life transitions. |
| Description | Text, repeatable | Keep within the therapist’s actual qualifications and scope. |
| Card image | Image, repeatable | Each card currently uses `images.room` or `images.details`. |
| Image alt text | Text | Currently empty decorative images; add meaningful alt text if informative. |
| Card CTA label and destination | Text + URL | Currently “Explore support” → `/classes`. |
| Section eyebrow and heading | Text | Currently “A place to start” / “Ways to find support”. |
| Closing support statement | Text | The paragraph under the cards in `Home()`. |
| Section CTA label and destination | Text + URL | Currently “Explore services” → `/classes`. |

## Editorial statement band

| Field | Type | Current location | Notes |
|---|---|---|---|
| Main statement | Text | `.statement` in `Home()` | Large editorial copy about the practice’s approach. |
| Supporting sentence | Text | `.statement` in `Home()` | Short context line. |
| CTA label and destination | Text + URL | `.statement` in `Home()` | Currently Learn More → `/about`. |
| Band background color | Style setting | `src/styles.css` `.statement` | Colima-style gray band; optionally expose as a theme setting. |

## Booking image band

`BookingBand()` is reused on the homepage and several inner pages.

| Field | Type | Current location | Notes |
|---|---|---|---|
| Background image | Image | `images.landscape` | Currently a landscape photo. |
| Image alt text | Text | `BookingBand()` | Currently “A peaceful landscape”. |
| Eyebrow | Text | `BookingBand()` | Currently “When you feel ready”. |
| Heading | Text | `BookingBand()` | Currently “Begin with a conversation.” |
| Supporting copy | Text | `BookingBand()` | Introductory consultation description. |
| CTA label and destination | Text + URL | `BookingBand()` | Currently a `mailto:` consultation link. |

## About page (`/about`)

| Field | Type | Current location | Notes |
|---|---|---|---|
| Page eyebrow and title | Text | `PageIntro()` called by `AboutPage()` | Currently “Your Name · Therapist” / “About this practice”. |
| Therapist portrait | Image | `images.portrait` | Currently used on the approach page; can be reused here. |
| Portrait alt text | Text | `AboutPage()` | Describe the therapist shown. |
| Intro eyebrow and heading | Text | `.about-split` in `AboutPage()` | Personal introduction section. |
| Personal biography | Text | `.about-split` in `AboutPage()` | Replace both starter paragraphs with confirmed biography, training, values, and appropriate service communities. |
| About CTA label and URL | Text + URL | `.about-split` | Currently “My approach” → `/our-instructors`. |
| Pull quote | Text | `.page-statement` in `AboutPage()` | General reassurance statement; not presented as a client testimonial. |
| Supporting quote text | Text | `.page-statement` | Short copy beneath the quote. |

## Approach page (`/our-instructors`)

| Field | Type | Current location | Notes |
|---|---|---|---|
| Page title | Text | `PageIntro()` called by `ApproachPage()` | Currently “A collaborative approach”. |
| Therapist name | Text | `.profile-split` | Share the same name field as header/footer. |
| Therapist portrait or room image | Image | `images.room` | Update image and alt text. |
| Verified credentials | Text | `.profile-credentials` | Replace only with accurate qualifications/license details. |
| Approach description | Text | `.profile-split` | Explain the therapist’s actual modalities and working style in accessible language. |
| Approach values | Repeatable list | `.value-row` in `ApproachPage()` | Each item has number, title, and description. |

## Services page (`/classes`)

| Field | Type | Current location | Notes |
|---|---|---|---|
| Page title | Text | `PageIntro()` called by `ServicesPage()` | Currently “Support for what you’re carrying”. |
| Service item | Repeatable object | `support` array | Current implementation has two items. |
| Service title | Text | `support[].title` | Use therapist-confirmed service/area names. |
| Service description | Text | `support[].copy` | Keep consistent with actual scope and training. |
| Service image | Image | `support[].image` | Currently room/detail photos. |
| Service image alt text | Text | `ServicesPage()` | Add accurate alt text when meaningful. |
| Service CTA label and URL | Text + URL | `.service-row` in `ServicesPage()` | Currently “Ask about support” → `/book-a-class`. |
| Closing heading and copy | Text | `.service-note` | Currently “Not sure where to begin?” and introductory text. |
| Closing CTA label and URL | Text + URL | `.service-note` | Currently “Book a consultation” → `/book-a-class`. |

## Location page (`/location`)

| Field | Type | Current location | Notes |
|---|---|---|---|
| Page title | Text | `PageIntro()` called by `LocationPage()` | Currently “A space to meet”. |
| Location/format heading | Text | `.location-layout` | Currently “Care that fits your day.” |
| Practice address or service area | Text | `.location-layout` | Do not publish a private address unless intended. |
| Online service regions | Text | `.location-layout` | List only regions where the therapist may provide services. |
| In-person access details | Text | `.location-layout` | Add confirmed transit/accessibility information. |
| Location image and alt text | Image + text | `images.details` and `LocationPage()` | Currently a comfortable interior. |
| Location CTA label and URL | Text + URL | `.location-layout` | Currently links to `/book-a-class`. |
| Map panel text | Text | `.map-placeholder` | Replace with a map only if the practice wants an address shown publicly. |

## Resources page (`/blog`)

The `items` array inside `ResourcesPage()` currently holds three starter resource cards.

| Field | Type | Notes |
|---|---|---|
| Page title | Text | Currently “Notes & resources”. |
| Resource title | Text, repeatable | Currently general reflection topics. |
| Resource category/date | Text, repeatable | Currently `Reflection`; can add a publication date. |
| Resource summary | Text, repeatable | Keep content general and reviewed by the therapist. |
| Resource CTA label and destination | Text + URL | Currently links to `/book-a-class`. Could become a real article route. |
| Resource disclaimer | Text | Currently says general reflections are not clinical advice. |

## Consultation page (`/book-a-class`)

| Field | Type | Current location | Notes |
|---|---|---|---|
| Page title and eyebrow | Text | `PageIntro()` called by `BookingPage()` | Currently “Book a consultation” / “A first conversation”. |
| Main heading and copy | Text | `.booking-page` | Describe the actual introductory session. |
| Booking method | URL or email | `.booking-page` | Currently a `mailto:` link. Can be replaced with a scheduling URL. |
| CTA label | Text | `.booking-page` | Currently “Email to schedule”. |
| Booking image and alt text | Image + text | `images.hero` and `BookingPage()` | Currently uses the teleconsultation image. |
| Session length | Text | `.booking-details` | Currently a setup placeholder. |
| Format and availability | Text | `.booking-details` | Add confirmed online/in-person options. |
| Fees and insurance | Text | `.booking-details` | Add current, confirmed information. |
| Contact email, phone, location | Email, phone, text | `.booking-contact` | Keep in sync with footer and dashboard profile. |

## FAQ page (`/faq`) and shared FAQs

Questions are stored in the `faqs` array near the top of `src/main.jsx` and used on `/faq`.

| Field | Type | Notes |
|---|---|---|
| FAQ question | Text, repeatable | One per accordion row. |
| FAQ answer | Text, repeatable | Keep current with practice policies. |
| FAQ page title | Text | Currently “Questions, answered”. |
| FAQ image and alt text | Image + text | Uses `images.details`. |

## Footer and professional details

| Field | Type | Current location | Notes |
|---|---|---|---|
| Footer name | Text | `Footer()` | Share the site identity field. |
| Footer description | Text | `Footer()` | Short description/tagline. |
| Footer location and format | Text | `Footer()` | Currently “Your City · Online sessions”. |
| Email | Email | `Footer()` and CTA links | Currently `hello@yourpractice.com`; use one shared contact field. |
| Phone | Phone | `Footer()` | Currently placeholder `(555) 555-5555`. |
| Footer navigation | Repeatable links | `Footer()` | Labels and destinations for About, Services, Location, Consultation. |
| Social links | URLs | `Footer()` | Instagram and LinkedIn currently point to placeholder anchors. |
| Copyright year and name | Text/automatic year | `Footer()` | Currently hardcoded 2026 and placeholder name. |
| Privacy/professional information URL | URL | `Footer()` | Currently placeholder `#privacy`. |
| General-information disclaimer | Text | `Footer()` | Review for the therapist’s jurisdiction and professional requirements. |

## Image fields

The `images` object near the top of `src/main.jsx` defines shared images:

| Key | Used in | Current role |
|---|---|---|
| `hero` | Home hero and consultation page | Teletherapy session image at `public/images/teleconsultation.png` |
| `room` | Support card, Services page, Approach page | Therapy room image |
| `details` | Support card, Location page, FAQ page | Interior/detail image |
| `landscape` | Shared booking band | Wide background image |
| `portrait` | About page | Therapist portrait |

When an image changes, update the relevant `alt` text too. Dashboard uploads should be saved to a public/media directory and the resulting path or URL assigned to the matching image field.

## Suggested dashboard data model

```js
{
  therapist: {
    name: "Your Name",
    profession: "Therapist",
    location: "Your City",
    email: "hello@yourpractice.com",
    phone: "",
    bookingUrl: "",
    serviceRegions: [],
    serviceFormat: "Online sessions",
    hero: {
      image: "/images/teleconsultation.png",
      imageAlt: "A client and therapist meeting through a laptop video call",
      eyebrow: "THERAPY · YOUR CITY / ONLINE",
      headline: "Taking care of your mind, body and whole self.",
      description: "A thoughtful space...",
      ctaLabel: "Book a Consultation",
      ctaUrl: "/book-a-class"
    },
    supportAreas: [
      { title: "...", description: "...", image: "/images/support-1.jpg", ctaLabel: "Explore support", ctaUrl: "/classes" }
    ],
    statement: { heading: "...", description: "...", ctaLabel: "Learn More", ctaUrl: "/about" },
    about: { biography: "...", training: "...", values: [{ title: "...", description: "..." }] },
    approach: { credentials: "...", description: "...", values: [{ title: "...", description: "..." }] },
    services: [{ title: "...", description: "...", image: "/images/service.jpg" }],
    location: { address: "", onlineRegions: [], accessibility: "" },
    resources: [{ title: "...", category: "Reflection", summary: "...", url: "" }],
    consultation: { image: "/images/teleconsultation.png", description: "...", bookingUrl: "" },
    practicalInfo: { sessionLength: "", format: "", fees: "", insurance: "", cancellationPolicy: "" },
    faqs: [{ question: "...", answer: "..." }],
    socialLinks: { instagram: "", linkedin: "" },
    privacyUrl: ""
  }
}
```

Before publishing, replace the placeholder name, contact data, location, service format, service descriptions, credentials, rates, and policies with therapist-confirmed information. Confirm that all services and service regions match the therapist’s qualifications and professional requirements.
