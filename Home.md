# ASTAM Correlator

The ASTAM Correlator is a vulnerability navigation and consolidation tool for web applications, capable of correlating
and merging different Static and Dynamic scans indicating the same vulnerability. This improves
scan results by combining findings that are symptoms of the same weakness, providing:

- More information on a vulnerability as a whole
- Reduced duplicate vulnerabilities from multiple SAST/DAST scans



# Plugins

This project also comes with plugins for various dynamic scanning tools to improve the performance of those tools. Plugins 
are capable of parsing the source code for a project to detect endpoints configured by that project. This can provide a starting point for most, if not all, of the exposed endpoints of a target application, improving performance and coverage.

# Supported Web Frameworks
The following frameworks are supported by the Correlator route detection process:

- ASP.NET MVC
- ASP.NET Web Forms
- Struts
- Django
- Ruby on Rails
- Spring MVC
- JSP

# Contributors

This project is a modification of Denim Group's software ThreadFix, Community Edition, which provides the [Hybrid Analysis Mapping (HAM)](https://github.com/denimgroup/threadfix/wiki/HAM-Merging-Process-Explained) that runs the correlation. A collaboration between Denim Group Ltd., and Secure
Decisions, a subdivision of Applied Visions Inc., has improved upon the open-source ThreadFix tool
with a focused interface and improved HAM capabilities.

The original ThreadFix project can be found here: https://github.com/denimgroup/threadfix