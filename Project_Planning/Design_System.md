# Design System Specification
## Smart Factory: Make in India Simulator

This document defines the visual language, typography, color palette, and component styles to ensure consistency across the application.

---

## 1. Brand Identity

**Product Name:** Smart Factory Bharat  
**Tagline:** "Build. Automate. Scale."  
**Tone:** Professional, Educational, Encouraging, Industrial yet Modern  
**Visual Metaphor:** Digital Twin of an Indian Factory (clean lines, data overlays, vibrant status indicators)

---

## 2. Color Palette

### Primary Colors (Brand)
| Name | Hex | Usage |
| :--- | :--- | :--- |
| **Bharat Blue** | `#1E40AF` | Primary buttons, headers, active states |
| **Sky Light** | `#DBEAFE` | Backgrounds for cards, hover states |
| **Deep Navy** | `#1E3A8A` | Text headings, footer |

### Secondary Colors (Industry)
| Name | Hex | Usage |
| :--- | :--- | :--- |
| **Steel Grey** | `#64748B` | Secondary buttons, borders, icons |
| **Machine Silver** | `#F1F5F9` | App background, panel backgrounds |
| **Carbon Dark** | `#334155` | Body text, labels |

### Semantic Colors (Status & Feedback)
| Name | Hex | Usage |
| :--- | :--- | :--- |
| **Success Green** | `#10B981` | Positive KPIs, profit, completed projects |
| **Warning Amber** | `#F59E0B` | Bottlenecks, low morale, medium risk |
| **Error Red** | `#EF4444` | Bankruptcy risk, defects, high risk, errors |
| **Info Cyan** | `#06B6D4` | Tooltips, information modals |

### Indian Context Colors
| Name | Hex | Usage |
| :--- | :--- | :--- |
| **Saffron Accent** | `#FF9933` | Special notifications, government schemes |
| **Green Accent** | `#138808` | Sustainability metrics, PLI bonuses |

---

## 3. Typography

**Font Family:** 'Inter', sans-serif (Clean, readable on mobile, supports Devanagari for Hindi)  
**Fallback:** system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif

### Type Scale
| Token | Size | Weight | Line Height | Usage |
| :--- | :--- | :--- | :--- | :--- |
| `text-xs` | 0.75rem (12px) | 400 | 1rem | Captions, footnotes |
| `text-sm` | 0.875rem (14px) | 400/500 | 1.25rem | Body text, labels |
| `text-base` | 1rem (16px) | 400/500 | 1.5rem | Paragraphs, button text |
| `text-lg` | 1.125rem (18px) | 500/600 | 1.75rem | Subheadings, card titles |
| `text-xl` | 1.25rem (20px) | 600/700 | 1.75rem | Section headers |
| `text-2xl` | 1.5rem (24px) | 700 | 2rem | Page titles, KPI values |
| `text-4xl` | 2.25rem (36px) | 800 | 2.5rem | Dashboard big numbers |

**Hindi Support:** Ensure font weights are legible in Devanagari script. Test with "स्मार्ट फ़ैक्टरी" text.

---

## 4. Iconography

**Library:** Lucide React (Clean, stroke-based, consistent)  
**Size Standard:** 20px for inline, 24px for buttons, 32px for feature cards.

### Key Icons Map
| Concept | Icon Name | Color |
| :--- | :--- | :--- |
| Operations/Floor | `factory` or `conveyor` | Bharat Blue |
| BPA/Automation | `cpu` or `bot` | Success Green |
| MPA/Strategy | `briefcase` or `trending-up` | Deep Navy |
| Cash/Money | `indian-rupee` | Success Green |
| Morale/People | `users` or `smile` | Warning Amber |
| Time/Turn | `clock` or `calendar` | Steel Grey |
| Alert/Event | `alert-triangle` or `bell` | Error Red |
| Settings | `settings` | Steel Grey |
| Report/Chart | `bar-chart-3` | Info Cyan |

---

## 5. Component Styles

### Buttons
- **Primary:** bg-BharatBlue, text-white, rounded-md, px-4, py-2, hover:bg-DeepNavy
- **Secondary:** bg-white, border-2 border-SteelGrey, text-CarbonDark, hover:bg-SkyLight
- **Danger:** bg-ErrorRed, text-white, hover:bg-red-700
- **Disabled:** bg-Grey-200, text-Grey-400, cursor-not-allowed
- **Mobile Size:** Min height 44px (touch target)

### Cards (Panels)
- **Background:** bg-white
- **Border:** border border-Slate-200
- **Shadow:** shadow-sm (elevation 1)
- **Radius:** rounded-lg (8px)
- **Padding:** p-4 (16px)
- **Hover State:** shadow-md, border-BharatBlue (subtle lift)

### Inputs & Forms
- **Border:** border-Slate-300, focus:border-BharatBlue, focus:ring-2 focus:ring-SkyLight
- **Label:** text-sm, font-medium, text-CarbonDark
- **Error State:** border-ErrorRed, text-ErrorRed helper text

### Badges (Status Indicators)
- **Success:** bg-green-100, text-green-800
- **Warning:** bg-amber-100, text-amber-800
- **Error:** bg-red-100, text-red-800
- **Info:** bg-cyan-100, text-cyan-800
- **Style:** px-2, py-0.5, rounded-full, text-xs, font-semibold

---

## 6. Layout & Spacing

### Grid System
- **Mobile:** Single column, full width
- **Tablet:** 2-column grid
- **Desktop:** 3-4 column grid
- **Gutter:** 16px (gap-4)

### Spacing Scale (Tailwind-based)
- `space-y-2` (8px) - Tight grouping (labels + inputs)
- `space-y-4` (16px) - Standard card spacing
- `space-y-6` (24px) - Section separation
- `space-y-8` (32px) - Page section gaps

### Container Max Widths
- Mobile: 100%
- Tablet: 768px
- Desktop: 1280px (centered)

---

## 7. Data Visualization (Charts)

**Library:** Recharts  
**Style Guidelines:**
- **Line Charts:** Smooth curves, 3px stroke, dots on hover only.
- **Bar Charts:** Rounded tops, gap between bars.
- **Colors:** Use semantic palette (Green for good, Red for bad).
- **Tooltips:** White bg, shadow-lg, rounded-md, bold key values.
- **Grid Lines:** Dashed, light grey (#E2E8F0).
- **Font:** Inter, 12px for axis labels.

### Example Chart Config
```typescript
const chartTheme = {
  backgroundColor: '#ffffff',
  textColor: '#334155',
  gridColor: '#E2E8F0',
  primaryColor: '#1E40AF',
  successColor: '#10B981',
  warningColor: '#F59E0B',
  errorColor: '#EF4444',
};
```

---

## 8. Accessibility (A11y)

- **Contrast Ratio:** Minimum 4.5:1 for normal text, 3:1 for large text.
- **Focus States:** Visible outline (2px solid BharatBlue) for keyboard navigation.
- **Screen Readers:** All icons must have `aria-label`. Charts must have text summaries.
- **Color Blindness:** Never use color alone to convey meaning. Add icons or patterns (e.g., striped bars for "warning").
- **Touch Targets:** Minimum 44x44px for all interactive elements.

---

## 9. Localization (i18n) Considerations

- **Text Expansion:** Hindi text can be 20-30% longer than English. Design buttons/cards with flexible width.
- **Date Format:** DD/MM/YYYY (Indian standard).
- **Number Format:** 
  - Currency: ₹1,25,000 (Lakhs format) NOT ₹125,000.
  - Decimals: Use comma for thousands/lakhs, period for decimals.
- **RTL Support:** Not needed (Hindi is LTR), but keep layout flexible.

---

## 10. Implementation Checklist

- [ ] Install `inter` font from Google Fonts
- [ ] Configure `tailwind.config.js` with custom colors
- [ ] Create `<Button>`, `<Card>`, `<Badge>` reusable components
- [ ] Set up Recharts theme provider
- [ ] Test color contrast with WebAIM tool
- [ ] Verify Hindi text rendering in all components
- [ ] Create Figma/Sketch library for designers (optional)
