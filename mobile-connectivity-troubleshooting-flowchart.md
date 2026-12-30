
# Mobile Device Connectivity Troubleshooting Flowchart

**Project:** CompTIA A+ 220-1201 — Objective 1.2  
**Purpose:** Identify the appropriate mobile-device connection based on a customer's needs.

## Troubleshooting Flowchart

```mermaid
flowchart TD
    A[Customer needs mobile connectivity] --> B{What does the customer need?}

    B -->|Charging or data transfer| C[Identify the USB connector]
    B -->|Wireless accessories| D[Bluetooth]
    B -->|Contactless payment or access| E[NFC]
    B -->|Share mobile internet| F{How many devices?}

    C --> G[Check connector compatibility]
    D --> H[Check Bluetooth compatibility]
    E --> I[Check NFC compatibility]

    F -->|Multiple devices| J[Hotspot]
    F -->|One device| K[Tethering]

    J --> L[Check provider support and possible charges]
    K --> L
```

## Connection Technology Reference

| Customer requirement | Technology |
|---|---|
| Charging and data transfer | USB |
| Wireless headphones | Bluetooth |
| Contactless payments | NFC |
| Access control | NFC |
| Internet for multiple devices | Hotspot |
| Internet for one connected device | Tethering |

## Important Troubleshooting Considerations

1. Identify the customer's device and its supported connectors.
2. Determine whether the connection needs to be wired or wireless.
3. Select the appropriate connection technology.
4. Check compatibility before recommending a cable or connection.
5. Check mobile-provider restrictions and possible charges when using hotspot or tethering.

## Conclusion

This flowchart provides a basic decision-making process for identifying mobile-device connectivity options. It demonstrates how a technician can match a customer's needs with the appropriate connection technology.
