# 🔐 SOC 2 Control Mapping Tool

An interactive web application for mapping AWS Shared Responsibility Model components to SOC 2 Trust Services Criteria. This tool helps security professionals, compliance officers, and cloud architects understand the relationship between AWS infrastructure controls and SOC 2 compliance requirements.

![Project Banner](https://img.shields.io/badge/SOC_2-Compliance-blue) ![AWS](https://img.shields.io/badge/AWS-Security-orange) 

---

## 📋 Project Description

This tool provides an intuitive, visual interface for understanding how AWS's shared responsibility model aligns with SOC 2 Trust Services Criteria. It maps five key AWS infrastructure responsibilities to their corresponding security and availability controls defined in SOC 2 Type II audits.

### Key Features

- **Interactive Mapping Interface**: Click-to-select AWS responsibilities and match them with SOC 2 controls
- **Real-time Progress Tracking**: Visual progress bar and statistics dashboard
- **Educational Guide**: Built-in reference showing all correct mappings
- **Professional UI**: Dark-themed, enterprise-grade interface with smooth animations
- **Compliance Metrics**: Track Security vs Availability control mappings
- **Visual Feedback**: Toast notifications and status indicators for user actions

---

## 🎯 Purpose & Use Cases

### Educational
- **Security Training**: Teach teams about cloud compliance frameworks
- **Certification Prep**: Help professionals studying for security certifications
- **Onboarding**: Orient new team members to AWS security concepts

### Professional
- **Compliance Planning**: Understand control relationships for audit preparation
- **Risk Assessment**: Identify AWS responsibilities in your security posture
- **Documentation**: Reference tool for security documentation
- **Client Presentations**: Demonstrate compliance understanding

### Audit Support
- **Control Mapping**: Document AWS-to-SOC2 control relationships
- **Gap Analysis**: Identify areas requiring additional controls
- **Evidence Collection**: Support compliance audit processes

---

## 🏗️ Architecture & Design

### Technology Stack
- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with custom properties and animations
- **Vanilla JavaScript**: No frameworks, pure ES6+ implementation
- **Responsive Design**: Mobile-first approach with breakpoints

### Design Principles
- **Dark Mode First**: Reduced eye strain for extended use
- **Glass Morphism**: Modern UI with backdrop blur effects
- **Micro-interactions**: Smooth transitions and hover states
- **Accessibility**: High contrast ratios and keyboard navigation
- **Performance**: Lightweight with no external dependencies

---

## 📊 SOC 2 Trust Services Coverage

### Security Criteria (CC6.x, CC7.x)
1. **CC6.6** - Physical Access Controls
2. **CC6.1** - Logical Access Security
3. **CC6.2** - System Authorization & Design
4. **CC7.2** - System Monitoring & Vulnerability Management

### Availability Criteria (A1.x)
5. **A1.2** - System Availability & Performance

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- No server or installation required

### Installation

1. **Clone or Download**
   ```bash
   git clone https://github.com/yourusername/soc2-aws-mapper.git
   cd soc2-aws-mapper
   ```

2. **Open in Browser**
   ```bash
   # Simply open the HTML file
   open index.html
   # or
   double-click index.html
   ```

3. **Optional: Use Local Server**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js
   npx http-server
   
   # Then visit: http://localhost:8000
   ```

---

## 💡 How to Use

### Step-by-Step Guide

1. **Select AWS Responsibility**
   - Click any card on the left panel (AWS Responsibilities)
   - The card will highlight in purple
   - A hint will appear suggesting the next action

2. **Map to SOC 2 Control**
   - Click the corresponding SOC 2 control on the right panel
   - Correct mappings will turn green with a checkmark
   - Incorrect selections will show an error notification

3. **Track Progress**
   - Watch the progress bar fill up (20% per correct mapping)
   - Monitor statistics in the header and summary cards
   - Complete all 5 mappings to achieve 100%

4. **View Mapping Guide**
   - Click "View Mapping Guide" button at the bottom
   - See all correct mappings in a detailed modal
   - Use as reference for learning

5. **Reset and Practice**
   - Click "Reset All" to clear all mappings
   - Practice multiple times to reinforce learning

---

## 🎨 UI Components

### Header Section
- **Logo & Title**: Project branding
- **Statistics Cards**: Real-time mapping count and completion percentage
- **Progress Bar**: Visual representation of overall progress

### Workspace Panels
- **AWS Panel** (Left): 5 AWS Shared Responsibility items
- **SOC 2 Panel** (Right): 5 Trust Services Criteria
- **Interactive Cards**: Hover effects, selection states, and completion indicators

### Summary Dashboard
- **Security Controls Counter**: Tracks CC6.x and CC7.x mappings
- **Availability Controls Counter**: Tracks A1.x mappings
- **Compliance Score**: Overall accuracy percentage

### Modal Components
- **Mapping Guide Modal**: Detailed view of all correct mappings
- **Toast Notifications**: Success/error feedback for user actions

---

## 🔍 Correct Mappings Reference

| AWS Responsibility | Code | SOC 2 Control | Category |
|-------------------|------|---------------|----------|
| Physical Security of Data Centers | AWS-PHY-001 | CC6.6 - Physical Access Controls | Security |
| Network Infrastructure Security | AWS-NET-002 | CC6.1 - Logical Access Security | Security |
| Virtualization Infrastructure | AWS-VRT-003 | CC6.2 - System Authorization & Design | Security |
| Managed Service Maintenance | AWS-MGD-004 | CC7.2 - System Monitoring | Security |
| Infrastructure Availability & Redundancy | AWS-AVL-005 | A1.2 - System Availability | Availability |

---

## 🛠️ Customization

### Modifying Content

**Add New Mappings:**
```javascript
// Edit awsData array in script section
const awsData = [
    {
        id: 'aws6',
        code: 'AWS-NEW-006',
        title: 'Your New AWS Control',
        desc: 'Description here',
        mapping: 'soc6' // Must match SOC 2 ID
    }
];

// Add corresponding SOC 2 control
const soc2Data = [
    {
        id: 'soc6',
        code: 'CC8.1',
        title: 'New SOC 2 Control',
        desc: 'Control description',
        category: 'Security' // or 'Availability'
    }
];
```

### Styling Customization

**Color Scheme:**
```css
/* Primary gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Success color */
border-color: #10b981;

/* Background */
background: #0a0e1a;
```

---

## 📱 Browser Compatibility

| Browser | Minimum Version | Status |
|---------|----------------|--------|
| Chrome | 90+ | ✅ Fully Supported |
| Firefox | 88+ | ✅ Fully Supported |
| Safari | 14+ | ✅ Fully Supported |
| Edge | 90+ | ✅ Fully Supported |
| Opera | 76+ | ✅ Fully Supported |

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the Repository**
2. **Create Feature Branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit Changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to Branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open Pull Request**

### Contribution Ideas
- Add more AWS/SOC 2 mappings
- Implement export functionality (PDF, CSV)
- Add quiz mode with scoring
- Multi-language support
- Dark/light theme toggle
- Integration with compliance APIs



## 🔒 Security & Compliance Note

**Important**: This tool is for educational and reference purposes only. It does not constitute professional security advice or replace formal SOC 2 audit processes. Always consult with qualified security professionals and auditors for compliance matters.

---

## 📚 Additional Resources

### SOC 2 Resources
- [AICPA SOC 2 Overview](https://www.aicpa.org/interestareas/frc/assuranceadvisoryservices/aicpasoc2report.html)
- [Trust Services Criteria](https://www.aicpa.org/content/dam/aicpa/interestareas/frc/assuranceadvisoryservices/downloadabledocuments/trust-services-criteria.pdf)

### AWS Resources
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/)
- [AWS Security Best Practices](https://aws.amazon.com/architecture/security-identity-compliance/)

### Compliance Frameworks
- [ISO 27001](https://www.iso.org/isoiec-27001-information-security.html)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [PCI DSS](https://www.pcisecuritystandards.org/)

---

## 👥 Authors & Acknowledgments

**Created by**: Security Compliance Team  
**Maintained by**: Open Source Community

### Special Thanks
- AWS Documentation Team
- AICPA for SOC 2 Trust Services Criteria
- Security professionals who reviewed the mappings

---


---

## 🗺️ Roadmap

### Version 1.1 (Planned)
- [ ] Export mappings to PDF
- [ ] Print-friendly view
- [ ] Save progress to local storage
- [ ] Add more AWS services

### Version 2.0 (Future)
- [ ] Multi-framework support (ISO 27001, NIST)
- [ ] User accounts and progress tracking
- [ ] Collaborative mapping sessions
- [ ] API integration with compliance tools

---

## 📈 Project Statistics

- **Lines of Code**: ~800
- **File Size**: < 100KB
- **Load Time**: < 1 second
- **Dependencies**: 0
- **Browser Support**: 95%+

---

<div align="center">

**Made with ❤️ for the Security & Compliance Community**


[⬆ Back to Top](#-soc-2-control-mapping-tool)

</div>
