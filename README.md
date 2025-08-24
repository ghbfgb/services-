# SOC Services Website

A modern, responsive website for Security Operations Center (SOC) services. This website showcases your SOC services and the open source tools you use to provide comprehensive security solutions.

## Features

- **Modern Design**: Clean, professional design with smooth animations
- **Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive**: Smooth scrolling navigation and hover effects
- **SOC Tools Showcase**: Displays popular open source security tools
- **Easy to Customize**: Simple structure for easy modifications

## Files Structure

```
services/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## Getting Started

1. **Open the website**: Simply open `index.html` in your web browser
2. **Local server** (recommended): Use a local server for better performance
   - Python: `python -m http.server 8000`
   - Node.js: `npx serve .`
   - PHP: `php -S localhost:8000`

## Customization

### Updating Company Information

Edit the following sections in `index.html`:

- **Company name**: Update the logo text in the navigation
- **Contact information**: Modify the contact section with your details
- **Services**: Add or modify services in the services section

### Adding/Modifying SOC Tools

The tools section includes popular open source SOC tools:

1. **Wazuh** - SIEM and EDR platform
2. **Suricata** - Network IDS/IPS
3. **Zeek (Bro)** - Network analysis framework
4. **OSSEC** - Host-based IDS
5. **Snort** - Network intrusion prevention
6. **ELK Stack** - Logging and analytics
7. **MISP** - Threat intelligence platform
8. **TheHive** - Incident response platform

To add a new tool, copy the tool card structure:

```html
<div class="tool-card">
    <div class="tool-image">
        <img src="path-to-image" alt="Tool Name">
    </div>
    <h3>Tool Name</h3>
    <p>Tool description goes here.</p>
    <div class="tool-tags">
        <span class="tag">Category 1</span>
        <span class="tag">Category 2</span>
    </div>
</div>
```

### Styling Customization

The website uses a modern color scheme:
- Primary Blue: `#2563eb`
- Dark Blue: `#1e293b`
- Light Gray: `#f8fafc`
- Text Gray: `#64748b`

You can modify colors in `styles.css` to match your brand.

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Performance

The website is optimized for:
- Fast loading times
- Smooth animations
- Mobile responsiveness
- SEO-friendly structure

## Support

For any questions or customization needs, feel free to modify the code or contact your development team.

## License

This website template is free to use and modify for your SOC services business.
