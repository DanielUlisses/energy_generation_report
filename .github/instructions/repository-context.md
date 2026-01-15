# Repository Architecture & AI Agent Instructions

## Repository Overview

This repository contains the **Energy Generation Report** Home Assistant custom component for solar energy generation reporting and billing period management.

### Repository Structure
```
energy_generation_report/
├── custom_components/              # Home Assistant custom integration
│   └── energy_generation_report/   # Solar energy generation reporting
├── .github/                        # GitHub Actions workflows & templates
│   ├── workflows/                  # CI/CD automation
│   └── instructions/               # AI agent guidance
├── DEVELOPMENT.md                  # Development environment setup
├── README.md                       # Component documentation
├── pyproject.toml                  # Python project configuration
├── requirements.txt                # Runtime dependencies
└── requirements-dev.txt            # Development dependencies
```

## Component Architecture

### Energy Generation Report
- **Purpose**: Solar energy generation reporting with billing period management
- **Technology Stack**: Home Assistant Custom Integration, ApexCharts
- **Key Features**: Grid consumption tracking, interactive charts, service integration
- **Dependencies**: Home Assistant Core 2024.1+, ApexCharts Card

## Related Repositories

This component was separated from a multi-component repository. Related repositories:

- **[Switch Energy Statistics Estimation](https://github.com/danielulisses/switch-energy-statistics-estimation)**: Multi-gang switch energy consumption tracking
- **[Zigbee Devices](https://github.com/danielulisses/zigbee-devices)**: Zigbee2MQTT device converters for Tuya switches

## Development Workflow

### Code Quality Standards
- **Formatter**: Black (88 character line length)
- **Import Sorting**: isort (black profile)
- **YAML Linting**: yamllint with relaxed line length (200 chars)
- **Pre-commit Hooks**: Automated formatting and validation

### Build & Release Process
- **Component Versioning**: manifest.json version management
- **Release Strategy**: GitHub releases with semantic versioning tags
- **HACS Integration**: Single-component repository with automatic discovery
- **CI/CD**: GitHub Actions for PR validation and automated releases

## AI Agent Guidance

### Context Understanding
When working with this repository, understand that:

1. **Single Component Focus**: This repository contains only the Energy Generation Report component
2. **Solar Energy Focus**: Specialized for tracking solar energy generation and billing periods
3. **Chart Integration**: Built for ApexCharts visualization and interactive reporting
4. **HACS Compatible**: Designed for easy installation and updates through HACS

### Code Patterns to Recognize

#### Home Assistant Integration Patterns
```python
# Standard integration entry point
async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up integration from a config entry."""

# Entity pattern with unique_id and device_info
class EnergyEstimationSensor(SensorEntity):
    def __init__(self, config_entry, description):
        self._attr_unique_id = f"{config_entry.entry_id}_{description.key}"
        self._attr_device_info = DeviceInfo(...)
```

#### Configuration Flow Patterns
```python
# Multi-step configuration with validation
class SwitchEnergyConfigFlow(config_entries.ConfigFlow, domain=DOMAIN):
    VERSION = 1

    async def async_step_user(self, user_input=None):
        # Handle gang count selection and power configuration
```

### File Naming Conventions
- **Components**: snake_case directory names
- **Python Files**: snake_case.py
- **Configuration**: lowercase with hyphens (e.g., .pre-commit-config.yaml)
- **Documentation**: UPPERCASE.md for root level, README.md for component docs

### Common Operations

#### Version Management
- Component uses semantic versioning in manifest.json
- Release workflow creates version tags (e.g., v1.2.3)
- HACS automatically detects component updates from releases

#### Development Commands
```bash
make setup          # Initialize development environment
make format lint    # Format and check code quality  
make commit-check   # Validate changes before commit
make help          # Show all available commands
```

### Testing Strategy
- **Manual Testing**: Use development environment with make commands
- **CI Validation**: GitHub Actions for structure validation and code quality
- **Integration Testing**: Test in Home Assistant development environment
- **Chart Testing**: Verify ApexCharts integration and visualization

## Component-Specific Context

### Energy Generation Report  
- **Chart Integration**: ApexCharts for visualization
- **Billing Periods**: Flexible billing cycle management
- **Data Entry**: Service-based data input system
- **Export Features**: Data export capabilities
- **Solar Focus**: Optimized for solar generation tracking
- **Interactive Reporting**: Dynamic chart updates and filtering
- **Period Management**: Customizable billing and reporting cycles
- **Grid Integration**: Tracks both generation and consumption data
This documentation provides comprehensive context for AI agents to understand the repository structure, development patterns, and component relationships for more effective assistance.
