# Energy Generation Report

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![GitHub release](https://img.shields.io/github/release/danielulisses/energy-generation-report.svg?style=for-the-badge)](https://github.com/danielulisses/energy-generation-report/releases)
[![GitHub stars](https://img.shields.io/github/stars/danielulisses/energy-generation-report.svg?style=for-the-badge)](https://github.com/danielulisses/energy-generation-report/stargazers)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg?style=for-the-badge)](https://github.com/psf/black)

A comprehensive Home Assistant custom integration for solar energy generation reporting with interactive charts and billing period management.

## ✨ Features

- **Billing Period Management**: Flexible billing cycles for utility tracking
- **Interactive Charts**: ApexCharts integration for beautiful visualizations
- **Grid Balance Tracking**: Monitor consumption vs generation balance
- **Data Export**: Export capabilities for external analysis
- **Service Integration**: Easy data entry through Home Assistant services
- **Cumulative Tracking**: Long-term energy balance monitoring

**Perfect for**: Solar installations, grid-tie systems, energy monitoring

## 🚀 Installation

### HACS Installation (Recommended)

1. **Install HACS** if you haven't already: [HACS Installation Guide](https://hacs.xyz/docs/setup/download)

2. **Add Custom Repository**:
   - Go to HACS → Integrations
   - Click the three dots menu (⋮) → Custom repositories
   - Add repository URL: `https://github.com/danielulisses/energy-generation-report`
   - Category: Integration
   - Click Add

3. **Install the Integration**:
   - Search for "Energy Generation Report" in HACS
   - Click Install
   - Restart Home Assistant

4. **Add the Integration**:
   - Go to Settings → Devices & Services → Integrations
   - Click "Add Integration"
   - Search for "Energy Generation Report"
   - Follow the configuration wizard

### Manual Installation

```bash
# Download the latest release
wget https://github.com/danielulisses/energy-generation-report/releases/download/v2.x.x/energy_generation_report.zip

# Extract to custom_components directory
unzip energy_generation_report.zip -d /config/custom_components/

# Restart Home Assistant
```

## 📖 Documentation

For detailed documentation, configuration examples, and troubleshooting, see:

- [📖 Full Documentation](custom_components/energy_generation_report/README.md)
- [🛠️ Development Guide](DEVELOPMENT.md)
- [📝 Examples](custom_components/energy_generation_report/examples.md)

## 🔧 Development

This repository uses a comprehensive development workflow with automated formatting and quality checks.

### Quick Development Setup
```bash
# One-command setup
make setup

# View all available commands  
make help

# Format and validate your code
make format lint

# Check if ready for commit
make commit-check
```

### Development Standards
- **Code Formatting**: Black (88 character line length)
- **Import Sorting**: isort (black profile)
- **YAML Linting**: yamllint with relaxed line length
- **Pre-commit Hooks**: Automated validation on commit

📖 **Detailed Development Guide**: [DEVELOPMENT.md](DEVELOPMENT.md)

## 💬 Support & Community

### 🐛 Issues & Bug Reports
Found a bug? Have a feature request? 
[🔗 Open an Issue](https://github.com/danielulisses/energy-generation-report/issues/new)

### 💡 Feature Requests  
We welcome suggestions for new features or improvements!
[💭 Suggest a Feature](https://github.com/danielulisses/energy-generation-report/discussions)

### ⭐ Show Support
If this integration is helpful, please:
- ⭐ **Star this repository**
- 🍴 **Share with the community** 
- 💝 **Contribute improvements**

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Made with ❤️ for the Home Assistant community**