# 365 business E-Invoice

In diesem Artikel werden die verschiedenen Runtime Packages für die 365 business E-Invoice Erweiterung, für Microsoft Dynamics 365 Business Central veröffentlicht.

Ein Runtime Package ist ein vorkompiliertes Anwendungspaket, dass Sie in Ihrer Microsoft Dynamics 365 Business Central On-Premise Installation verwenden können. Hierbei ist es wichtig die korrekte Version, für die bei Ihnen eingesetzte Plattform Version von Microsoft Dynamics 365 Business Central, zu verwenden.

## Anwendungsinformationen
**Version:** 25.4.420.30852<br>
**Zuletzt aktualisiert:** 26.12.2026

<div class="alert alert-info">
    <i class="fa-duotone fa-solid fa-circle-info fa-xl"></i>
    <strong>Hinweis</strong>
    Die aktuelle Dokumentation zu dieser Version finden Sie unter <a href="https://docs.365businessdev.com/de-de/365-business-E-Invoice/" target="_blank">https://docs.365businessdev.com/de-de/365-business-E-Invoice/</a>
</div>

### Abhängigkeiten 
 
| Name | Version |
| --- | --- | 
| E-Document Core | 25.0.0.0 oder neuer | 
| Email - Outlook REST API | 25.0.0.0 oder neuer | 
| 365 business API | 17.8.0.0 oder neuer | 
| 365 business development Extension License | 2.0.0.0 oder neuer | 


## Installation

Verwenden Sie folgenden Befehl zur Installation der 365 business E-Invoice Erweiterung für Microsoft Dynamics 365 Business Central, mit dem <a href="https://downloads.365businessdev.com/assets/Install-Apps.ps1" target="_blank" title="Download 365 business development App Installer">365 business development App Installer</a>:
```ps
.\Install-Apps.ps1 -apps @(
	'0f94d4ef-5c3a-4002-93f2-2a2be05219c0', # 365 business API by 365 business development
	'fcfc9bac-8f9b-402f-9e64-30a8287bc78f', # 365 business development Extension License by 365 business development
	'cf38c5e4-71de-4e90-b544-4b1689e1db3f'  # 365 business E-Invoice by 365 business development
)
```

<div class="alert alert-success">
    <i class="fa-duotone fa-solid fa-question-circle fa-xl"></i>
    <strong>Wussten Sie schon?</strong>
    Besuchen Sie unsere <a href="https://docs.365businessdev.com/de-de/installation/" target="_blank">Installationsdokumentation</a> für weitere Informationen.
</div>

## NuGet Feed

Die Runtime Packages für 365 business E-Invoice sind zusätzlich über unseren NuGet Feed verfügbar. Sie können den NuGet Feed beispielsweise in Ihren CI/CD-Pipelines verwenden, um die Pakete automatisch herunterzuladen und zu installieren, oder Sie verwenden den Feed für die Installation über PowerShell.

<i class="fa-duotone fa-light fa-box-open-full fa-xl" style="--fa-primary-color: #cda180; --fa-secondary-color: #cda180;"></i> [MSDyn365BCRuntimeApps NuGet Feed](https://dev.azure.com/365businessdev/Public/_artifacts/feed/MSDyn365BCRuntimeApps/NuGet/365businessdevelopment.365businessE-Invoice.runtime.cf38c5e4-71de-4e90-b544-4b1689e1db3f)

# Plattform Versionen

In der folgenden Tabelle sind die verschiedenen On-Premise Plattform Versionen aufgeführt, die für Microsoft Dynamics 365 Business Central verfügbar sind. Die entsprechende Funktionalität des eigentlichen Produkts oder der Erweiterung ist bei allen hier aufgeführten Versionen identisch.


 ## Business Central 2024 Release Wave 2 (BC 25)
 
| Platform Version | Business Central Version | Version | Download |
| --- | --- | --- | --- |
| `25.0.23364.24652` | Business Central 2024 Release Wave 2  | 25.1.306.18251 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.0.23364.24652) |
| `25.0.23364.25445` | Business Central 2024 Release Wave 2  | 25.1.306.18251 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.0.23364.25445) |
| `25.1.25873.25900` | Business Central 2024 Release Wave 2 Cumulative Update 1 | 25.1.306.18251 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.1.25873.25900) |
| `25.2.27733.27999` | Business Central 2024 Release Wave 2 Cumulative Update 2 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.2.27733.27999) |
| `25.3.28755.29378` | Business Central 2024 Release Wave 2 Cumulative Update 3 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.3.28755.29378) |
| `25.4.29661.29727` | Business Central 2024 Release Wave 2 Cumulative Update 4 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.4.29661.29727) |
| `25.5.30849.31109` | Business Central 2024 Release Wave 2 Cumulative Update 5 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.5.30849.31109) |
| `25.6.32556.0` | Business Central 2024 Release Wave 2 Cumulative Update 6 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.6.32556.0) |
| `25.7.33396.0` | Business Central 2024 Release Wave 2 Cumulative Update 7 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.7.33396.0) |
| `25.8.34727.0` | Business Central 2024 Release Wave 2 Cumulative Update 8 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.8.34727.0) |
| `25.9.36001.0` | Business Central 2024 Release Wave 2 Cumulative Update 9 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.9.36001.0) |
| `25.10.37185.0` | Business Central 2024 Release Wave 2 Cumulative Update 10 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.10.37185.0) |
| `25.11.38709.0` | Business Central 2024 Release Wave 2 Cumulative Update 11 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.11.38709.0) |
| `25.12.40060.0` | Business Central 2024 Release Wave 2 Cumulative Update 12 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.12.40060.0) |
| `25.13.41687.0` | Business Central 2024 Release Wave 2 Cumulative Update 13 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.13.41687.0) |
| `25.14.42772.0` | Business Central 2024 Release Wave 2 Cumulative Update 14 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.14.42772.0) |
| `25.15.44303.0` | Business Central 2024 Release Wave 2 Cumulative Update 15 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.15.44303.0) |
| `25.16.45420.0` | Business Central 2024 Release Wave 2 Cumulative Update 16 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.16.45420.0) |
| `25.17.46850.0` | Business Central 2024 Release Wave 2 Cumulative Update 17 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.17.46850.0) |
| `25.18.48229.0` | Business Central 2024 Release Wave 2 Cumulative Update 18 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=25.18.48229.0) |

 ## Business Central 2025 Release Wave 1 (BC 26)
 
| Platform Version | Business Central Version | Version | Download |
| --- | --- | --- | --- |
| `26.0.30643.32481` | Business Central 2025 Release Wave 1  | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.0.30643.32481) |
| `26.0.30643.33317` | Business Central 2025 Release Wave 1  | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.0.30643.33317) |
| `26.1.33404.33876` | Business Central 2025 Release Wave 1 Cumulative Update 1 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.1.33404.33876) |
| `26.2.34746.34832` | Business Central 2025 Release Wave 1 Cumulative Update 2 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.2.34746.34832) |
| `26.3.36158.36321` | Business Central 2025 Release Wave 1 Cumulative Update 3 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.3.36158.36321) |
| `26.4.37194.37206` | Business Central 2025 Release Wave 1 Cumulative Update 4 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.4.37194.37206) |
| `26.5.38752.38819` | Business Central 2025 Release Wave 1 Cumulative Update 5 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.5.38752.38819) |
| `26.6.40035.0` | Business Central 2025 Release Wave 1 Cumulative Update 6 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.6.40035.0) |
| `26.7.41681.0` | Business Central 2025 Release Wave 1 Cumulative Update 7 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.7.41681.0) |
| `26.8.42779.0` | Business Central 2025 Release Wave 1 Cumulative Update 8 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.8.42779.0) |
| `26.9.44297.0` | Business Central 2025 Release Wave 1 Cumulative Update 9 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.9.44297.0) |
| `26.10.45355.0` | Business Central 2025 Release Wave 1 Cumulative Update 10 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.10.45355.0) |
| `26.11.46853.0` | Business Central 2025 Release Wave 1 Cumulative Update 11 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.11.46853.0) |
| `26.12.48244.0` | Business Central 2025 Release Wave 1 Cumulative Update 12 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.12.48244.0) |
| `26.13.49690.0` | Business Central 2025 Release Wave 1 Cumulative Update 13 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.13.49690.0) |
| `26.14.50858.0` | Business Central 2025 Release Wave 1 Cumulative Update 14 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.14.50858.0) |
| `26.15.52147.0` | Business Central 2025 Release Wave 1 Cumulative Update 15 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.15.52147.0) |
| `26.16.53177.0` | Business Central 2025 Release Wave 1 Cumulative Update 16 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.16.53177.0) |
| `26.17.54050.0` | Business Central 2025 Release Wave 1 Cumulative Update 17 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.17.54050.0) |
| `26.18.55014.0` | Business Central 2025 Release Wave 1 Cumulative Update 18 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=26.18.55014.0) |

 ## Business Central 2025 Release Wave 2 (BC 27)
 
| Platform Version | Business Central Version | Version | Download |
| --- | --- | --- | --- |
| `27.0.38460.40242` | Business Central 2025 Release Wave 2  | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.0.38460.40242) |
| `27.1.41698.41776` | Business Central 2025 Release Wave 2 Cumulative Update 1 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.1.41698.41776) |
| `27.2.42879.0` | Business Central 2025 Release Wave 2 Cumulative Update 2 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.2.42879.0) |
| `27.3.44313.44331` | Business Central 2025 Release Wave 2 Cumulative Update 3 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.3.44313.44331) |
| `27.4.45366.45458` | Business Central 2025 Release Wave 2 Cumulative Update 4 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.4.45366.45458) |
| `27.5.46862.0` | Business Central 2025 Release Wave 2 Cumulative Update 5 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.5.46862.0) |
| `27.6.48260.0` | Business Central 2025 Release Wave 2 Cumulative Update 6 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.6.48260.0) |
| `27.7.49739.0` | Business Central 2025 Release Wave 2 Cumulative Update 7 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.7.49739.0) |
| `27.8.50894.0` | Business Central 2025 Release Wave 2 Cumulative Update 8 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.8.50894.0) |
| `27.9.52145.0` | Business Central 2025 Release Wave 2 Cumulative Update 9 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.9.52145.0) |
| `27.10.53179.0` | Business Central 2025 Release Wave 2 Cumulative Update 10 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.10.53179.0) |
| `27.11.54058.0` | Business Central 2025 Release Wave 2 Cumulative Update 11 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.11.54058.0) |
| `27.12.55425.0` | Business Central 2025 Release Wave 2 Cumulative Update 12 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.12.55425.0) |
| `27.13.57301.0` | Business Central 2025 Release Wave 2 Cumulative Update 13 | 25.4.415.29488 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=27.13.57301.0) |

 ## Business Central 2026 Release Wave 1 (BC 28)
 
| Platform Version | Business Central Version | Version | Download |
| --- | --- | --- | --- |
| `28.0.46665.48549` | Business Central 2026 Release Wave 1  | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.0.46665.48549) |
| `28.1.49838.49886` | Business Central 2026 Release Wave 1 Cumulative Update 1 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.1.49838.49886) |
| `28.2.50931.51034` | Business Central 2026 Release Wave 1 Cumulative Update 2 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.2.50931.51034) |
| `28.3.52162.52222` | Business Central 2026 Release Wave 1 Cumulative Update 3 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.3.52162.52222) |
| `28.4.53241.0` | Business Central 2026 Release Wave 1 Cumulative Update 4 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.4.53241.0) |
| `28.5.54151.0` | Business Central 2026 Release Wave 1 Cumulative Update 5 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.5.54151.0) |
| `28.6.55443.0` | Business Central 2026 Release Wave 1 Cumulative Update 6 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.6.55443.0) |
| `28.7.57329.0` | Business Central 2026 Release Wave 1 Cumulative Update 7 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.7.57329.0) |
| `28.8.59426.0` | Business Central 2026 Release Wave 1 Cumulative Update 8 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=28.8.59426.0) |

 ## Business Central 2026 Release Wave 2 (BC 29)
 
| Platform Version | Business Central Version | Version | Download |
| --- | --- | --- | --- |
| `29.0.54011.55407` | Business Central 2026 Release Wave 2  | 25.2.408.27270 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=29.0.54011.55407) |
| `29.1.57326.57497` | Business Central 2026 Release Wave 2 Cumulative Update 1 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=29.1.57326.57497) |
| `29.2.59433.0` | Business Central 2026 Release Wave 2 Cumulative Update 2 | 25.4.420.30852 | [Download](https://365businessapi.com/api/SoftwareDownload?AppId=cf38c5e4-71de-4e90-b544-4b1689e1db3f&version=29.2.59433.0) |


# Siehe auch
 - [Microsoft Learn - Runtime Packages Limitation (en-US)](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-creating-runtime-packages#limitations)