# Timing Parameters
**Nickname:** Timing  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAR8SURBVEhLpZVLTBtXFIbnzsPjYXDwIwQSIEAwNhgID2NDoeBH6piEohCCSl7UJqUl0AdO1IQ+grhQKRlVaZm0VLiVKk+UVHUrFaNWUYm6wJFasaiqUcUCdVF50YWXXrJ0e0YZZMapQpQjWRppPOe75//PPYcg9h7GNiYY9nCjEXjWvnyuqKRsg6/z88KXJhkvm7bwa4VLYjMzENb+75mji3G1nGFH8L2in/E7/EL0VW5GusjdkM7zC9LnphQ+XTAn1lDdXu13Tw0P4Sjtpz2RCTYk2Um7PDI0so0xziYSiez6+noWngcHB7NlVP1Wf8H78SB3DRMEUaXN88ToIR3h99jzYjfVnIQkkDASiWQD7uPpUvJQqoKq2eq2+VLhcFgBwjs749+Y3rcmutjRy//rTzNV5p1iXhR/4WZwA1khx2Ix5eM68oh8s+BD8TvDt/gbQ0KRK1a0jj82rAhO3THlEACqstSnZ82bwmjhfbGWCZzV5veeoxtWv2cvCCdpx9ri4mLW3dq+HdIF4z/xizjBL+MfDDGshXxdtIEn+dtRV2vHNkCqKbc8a9wU+grm45BzF2CDHcGX6ZZ4nz+wDSe/RHviD7k5/IC/hVUIeOL1erPj3JSkhQT9JxSf/PrJ1U8sGfBkN+B39hTuJEs3QPMa0ry1oBuIgly5kCndOQmSvMGOS7mVvMnfitZQR2WowrbfmbpjSecD/mCC2OfsyMDpbzK+KMh1lfZLd/Sjogp5SzesAKASkGu+QBDHuLelTw1xATwBP8D8j4y/CnmAh0ynAMmHXurLgFy/sSH8iJ3AS+wr4hVdULrHRYQeqikJADtZI9tJqwwt7Ga6km6mN+lifMl6S1MKmgPuSR5gjqpUTtdiKU+BXLmQdW4aA6S3vSuTyWSy4IP2ZzQaswACiQP60GoeYAGVKwC/tSkFcuVCQK5ac3kaKixD5lRIF4iDXOAJyAWejHOTkpvpVgB9+gv5gEdU9WOJgpk/GQ9WIavMy0Kt6ZCSvJE8KEMl2u5SW9hhaVAkCnFX8yX6m6rEfqdLMVmkbFGAPGA8gu1x8ibygAxygfHa7gLIMn97x2TRcDff5BQqwT2IVdq0DRXKm0wHtplKleRHSbOsyvUu3SuBJ1pIF9WWhDZ1WBwpaOE8wD+oCCeQSTzhP6ZctGFkWbObStItaJ+c68k1+gVJNV6F3NBfjPb5jysXTW3hPMCPiBEBMoL0yqgA0CVUvAqV5HoyQ7dLud01rxuKwliB09eR1bIqlxZAdBOEdwkxAkCcBL0z7ECu+5RDVCEf0M0SVLLCDgs+8sjOsKs1H07HuOvCdX1IbCXr8oadGsYBggmvIF44iXS7xnV/e1e6AnGp/YhN+6wtu8a1izy8ATf+FO3e8zqtGiO4yFfIGG1DOvns6aEnLhwrKtqaoNviY5QT2whLnTbJU6OSoDunkQFDC3+BDkbhMp5BB9ZmKasEcl2hGkUnVfLsK1MbjYRu8DNULP5F2fE8KpfuUvVCgCx+/qWvCWOQMIRdiN/7/v0v/gU4um1W6I1x1AAAAABJRU5ErkJggg==" alt="Timing Parameters Icon" width="24" height="24">

---

## Description
Define simulation timing and optional weather-driven time series.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Weather** | `Generic Data` | item | Optional weather data for time series inputs. |
| **Start Day** | `Integer` | item | Day-of-year index to start (0-based). Optional; default is 0. |
| **Start Hour** | `Integer` | item | Hour of day to start (0-23). Optional; default is 0. |
| **Duration (Hours)** | `Integer` | item | Simulation duration in hours. Optional; default is 24. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Timing Settings** | `Generic Data` | item | Simulation timing settings. |
