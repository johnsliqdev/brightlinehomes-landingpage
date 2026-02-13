# Bright Line Homes - Meta Ads Landing Page

A conversion-optimized landing page designed specifically for Facebook and Instagram advertising campaigns.

## Features

✅ **Conversion-Optimized Design**
- Lead capture form above the fold
- Clear call-to-action buttons
- Minimal distractions
- Mobile-responsive layout

✅ **Brand-Matched Styling**
- Teal (#2D909D) brand color
- Professional, clean design
- Matches brightlinehomes.com aesthetic

✅ **Meta Ads Integration Ready**
- Facebook Pixel tracking (needs configuration)
- Lead event tracking
- Single-page design for fast loading

✅ **Social Proof & Trust Signals**
- Customer testimonials
- Benefits section
- Licensed contractor information
- Phone and email contact info

## Setup Instructions

### 1. Configure Meta Pixel

In [landing-page.html](landing-page.html), find the commented Meta Pixel code (near the bottom) and:

1. Replace `YOUR_PIXEL_ID` with your actual Facebook Pixel ID
2. Uncomment the code blocks (remove `/*` and `*/`)
3. Uncomment the noscript tag

```javascript
// Look for this in the file:
fbq('init', 'YOUR_PIXEL_ID');
```

### 2. Connect Form to Backend

The form currently captures data but needs a backend endpoint. Options:

**Option A: Use a Form Service**
- [Formspree](https://formspree.io/)
- [Basin](https://usebasin.com/)
- [Netlify Forms](https://www.netlify.com/products/forms/)

**Option B: Send to Your CRM**
Update the form submission handler (around line 565):

```javascript
fetch('YOUR_FORM_ENDPOINT', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify(data)
})
```

**Option C: Email Integration**
Use services like SendGrid, Mailgun, or AWS SES

### 3. Update Contact Information

If needed, update:
- Phone number: `(801) 830-4926`
- Email address in the contact bar
- Any other business details

### 4. Deploy the Landing Page

**Quick Deploy Options:**

1. **Netlify** (Recommended - Free)
   ```bash
   # Install Netlify CLI
   npm install -g netlify-cli

   # Deploy
   netlify deploy --dir=. --prod
   ```

2. **Vercel**
   ```bash
   # Install Vercel CLI
   npm install -g vercel

   # Deploy
   vercel --prod
   ```

3. **GitHub Pages**
   - Push to GitHub
   - Enable GitHub Pages in repository settings

4. **Traditional Web Hosting**
   - Upload `landing-page.html` via FTP/SFTP
   - Rename to `index.html` if needed

## Testing Before Going Live

### Pre-Launch Checklist

- [ ] Form submits successfully
- [ ] Meta Pixel fires correctly (test with Facebook Pixel Helper extension)
- [ ] Mobile responsive (test on phone)
- [ ] All links work
- [ ] Phone number clickable on mobile
- [ ] Success message displays after form submission
- [ ] Page loads quickly (< 3 seconds)

### A/B Testing Recommendations

Test different variations:
- Headline copy
- CTA button text
- Form length (fewer fields may convert better)
- Above-the-fold imagery

## Meta Ads Setup Tips

### Campaign Structure
1. **Campaign Objective**: Lead Generation
2. **Ad Format**: Single Image or Video
3. **Landing Page**: Use the deployed URL

### Targeting Suggestions
- **Location**: Utah (or specific counties)
- **Age**: 30-65
- **Interests**: Home improvement, real estate, custom homes, interior design
- **Behaviors**: Engaged shoppers, likely to move

### Ad Creative Tips
- Showcase finished homes
- Highlight "Free Consultation" offer
- Use customer testimonials
- Emphasize Utah-local expertise
- Include trust signals (5-star reviews, licensed contractor)

## Conversion Tracking

Once Meta Pixel is set up, you'll track:
- **PageView**: When someone lands on the page
- **Lead**: When someone submits the form

Set up conversion events in Meta Events Manager to optimize ad delivery.

## Performance Optimization

Current optimizations:
- ✅ Single HTML file (no external dependencies)
- ✅ Inline CSS (no additional requests)
- ✅ Minimal JavaScript
- ✅ Mobile-first responsive design

## Customization

### Change Colors
Edit CSS variables in the `<style>` section:

```css
:root {
    --primary-teal: #2D909D;
    --dark-teal: #236e78;
    --charcoal: #333333;
    --light-gray: #f5f5f5;
    --white: #ffffff;
}
```

### Update Copy
All text can be edited directly in the HTML.

### Add Images
To add photos of completed homes, insert image tags in the appropriate sections.

## Support

For questions about this landing page:
- Review the HTML comments
- Check Meta's [Pixel documentation](https://www.facebook.com/business/help/952192354843755)

## License

© 2026 Bright Line Homes. All rights reserved.
License #14029191-5501
