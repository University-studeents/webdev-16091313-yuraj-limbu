# Accessibility and Usability Testing – ThriveLocal

**Project:** ThriveLocal – Community Wellbeing Website

**Module:** 505IT – HCI and Web Development

**Developer:** Yuraj Limbu

**Testing Date:** 8 December 2026

## 1. Evaluation Objective

The purpose of this evaluation was to examine the accessibility, responsiveness, performance and usability of the ThriveLocal website prototype.

## 2. Testing Tools

- Microsoft Edge Developer Tools
- Google Lighthouse
- Visual Studio Code Live Server
- Responsive device simulation
- Visual interface evaluation

## 3. Desktop Testing



The desktop homepage demonstrated a structured layout with readable typography, prominent action buttons, consistent colours and community imagery. The Guided Journey section displayed its interactive options horizontally to make effective use of the available screen space.

## 4. Mobile Testing



The mobile interface was evaluated using a simulated viewport of 400 × 839 pixels. The website adapted to the smaller screen by arranging content vertically and displaying full-width action buttons while maintaining its visual identity.

## 5. Lighthouse Audit Results

<img width="1127" height="752" alt="image" src="https://github.com/user-attachments/assets/0f893251-1713-49ed-a23b-65ae332a2d89" />


| Evaluation Category | Mobile Score | Assessment |
|---|---|---|
| Performance | 60/100 | Needs improvement |
| Accessibility | 100/100 | Excellent |
| Best Practices | 96/100 | Good |
| SEO | 91/100 | Good |

## 6. Analysis of Results

The Lighthouse audit achieved an accessibility score of 100, indicating that the audited homepage successfully satisfied the automated accessibility checks included in the assessment.

The best practices score of 96 and SEO score of 91 demonstrate positive results in these evaluation categories.

However, the performance score of 60 indicates opportunities for optimisation. Potential improvements include reducing image file sizes, optimising animations and improving resource loading efficiency. Further investigation of the detailed Lighthouse diagnostics would help establish the specific causes of reduced performance.

## 7. Accessibility Features

The website incorporates several accessibility features:

- Alternative text for images.
- Descriptive form labels.
- Visible keyboard focus indicators.
- Skip-to-content navigation.
- Responsive interface layouts.
- Required form fields and email validation.
- Reduced-motion accessibility support.
- Contrasting colours and readable typography.

## 8. Limitations

The automated accessibility score does not guarantee complete WCAG 2.2 compliance. Further manual testing, screen reader evaluation and testing with diverse users would provide more comprehensive accessibility evidence.

The recorded Lighthouse results relate to the mobile homepage audit conducted through a local development server. A separate desktop audit would provide additional comparative evidence.

## 9. Future Improvements

- Compress and optimise website images.
- Investigate performance bottlenecks.
- Optimise animation effects.
- Resolve the missing favicon warning.
- Conduct further keyboard and screen reader testing.
- Perform accessibility audits on additional website sections.

## 10. Conclusion

The evaluation demonstrated that ThriveLocal provides a responsive interface with strong automated accessibility results. The website achieved positive scores for accessibility, best practices and SEO, while performance optimisation remains an important opportunity for future improvement.
