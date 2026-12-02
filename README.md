# \# 🔐 Mediroza General Hospital – Penetration Testing Project

# 

# !\[Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)

# !\[Assessment](https://img.shields.io/badge/Assessment-Black--Box%20Pentesting-blue)

# !\[Training](https://img.shields.io/badge/Training-Networkwalks-green)

# !\[Status](https://img.shields.io/badge/Project-Completed-success)

# 

# \## 📌 Project Overview

# 

# This repository documents my hands-on experience completing a \*\*Black-Box Penetration Testing and Vulnerability Assessment\*\* of the Mediroza General Hospital web application as part of the Networkwalks Week 4 cybersecurity training project.

# 

# The project focused on identifying security weaknesses, demonstrating their potential impact, investigating exposed resources, and documenting actionable remediation recommendations.

# 

# The assessment was completed across four milestones (M1–M4), progressing from initial reconnaissance and access testing to data analysis and professional penetration testing report preparation.

# 

# \## 🎯 Project Objectives

# 

# \- Identify exposed directories and potential attack surfaces.

# \- Investigate authentication weaknesses and SQL injection vulnerabilities.

# \- Assess access controls protecting sensitive PDF documents.

# \- Examine PDF encryption and password strength.

# \- Analyze document metadata for information disclosure.

# \- Investigate exposed server directories and database backups.

# \- Evaluate the potential exposure of confidential organizational information.

# \- Document findings, risk levels, and remediation recommendations.

# 

# \## 🗂️ Project Milestones

# 

# \### M1 – Initial Access and Reconnaissance

# 

# \- Conducted initial website reconnaissance.

# \- Examined `robots.txt` for exposed directories.

# \- Investigated the patient login functionality.

# \- Identified username enumeration.

# \- Discovered SQL injection and authentication bypass.

# \- Accessed the patient portal and identified three encrypted PDF reports.

# 

# \### M2 – Data Extraction and Password Recovery

# 

# \- Generated PDF hashes using the Networkwalks Hash Calculator.

# \- Used the Networkwalks Password Cracker with its built-in wordlist.

# \- Tested additional password combinations using a JTR wordlist provided by the instructor.

# \- Recovered the PDF passwords and decrypted the third document for further analysis.

# 

# \### M3 – Deep Reconnaissance and Information Disclosure

# 

# \- Used ExifTool to examine PDF metadata.

# \- Identified author and comment fields containing internal information.

# \- Discovered a reference to a forgotten `/old` directory.

# \- Investigated directory listing exposure.

# \- Identified and retrieved an exposed SQL database backup.

# \- Examined the database structure to identify sensitive organizational records.

# 

# \### M4 – Professional Penetration Testing Report

# 

# Prepared a structured penetration testing report documenting:

# 

# \- Executive Summary

# \- Scope and Methodology

# \- Findings and Proof of Exploitation

# \- Risk Rating and Analysis

# \- Recommendations and Remediation

# \- Conclusion

# 

# \## 🛠️ Tools and Technologies

# 

# | Tool | Purpose |

# |---|---|

# | Web Browser | Website reconnaissance and access testing |

# | cURL | Retrieving and examining robots.txt |

# | Networkwalks Hash Calculator | Generating PDF hashes |

# | Networkwalks Password Cracker | PDF password recovery |

# | JTR Wordlist | Additional password testing |

# | qpdf | PDF decryption |

# | ExifTool | PDF metadata analysis |

# | wget | Retrieving the database backup |

# | SQL / Text Editor | Database backup inspection |

# 

# \## 🚨 Vulnerabilities Identified

# 

# The assessment identified seven security findings.

# 

# | No. | Vulnerability | Risk Rating |

# |---|---|---|

# | 1 | Username Enumeration | Medium |

# | 2 | SQL Injection – Authentication Bypass | Critical |

# | 3 | Unauthorized Access to Encrypted Patient PDFs | High |

# | 4 | Weak PDF Password Protection | High |

# | 5 | Sensitive Information Disclosure Through PDF Metadata | Medium |

# | 6 | Exposed Backup Directory and Directory Listing | Critical |

# | 7 | Exposure of Confidential Staff and Shareholder Information | Critical |

# 

# \### Risk Distribution

# 

# \- 🔴 Critical: 3

# \- 🟠 High: 2

# \- 🟡 Medium: 2

# \- 🟢 Low: 0

# 

# \*\*Overall Risk Assessment: CRITICAL\*\*

# 

# \## 💡 Key Learning Outcomes

# 

# Through this project, I strengthened my practical understanding of:

# 

# \- Web application reconnaissance.

# \- Authentication vulnerabilities and username enumeration.

# \- SQL injection and authentication bypass.

# \- PDF encryption and password recovery techniques.

# \- Metadata analysis and information disclosure.

# \- Directory listing and exposed backup risks.

# \- SQL database inspection.

# \- Vulnerability classification and risk assessment.

# \- Professional penetration testing documentation.

# 

# One of my biggest takeaways was understanding how seemingly unrelated vulnerabilities can be chained together, potentially resulting in significant security exposure.

# 

# \## 📚 Learning Support and Acknowledgment

# 

# Throughout this project, I benefited from the instructor's guidance and the provided solution materials, which helped me understand the different testing phases, validate my approach, and learn from the challenges encountered during the exercises.

# 

# I'm grateful for the support and the opportunity to gain practical exposure to penetration testing concepts and tools.

# 

# 

# \## ⚠️ Disclaimer

# 

# This project was conducted as part of an authorized educational cybersecurity training exercise.

# 

# All activities were intended strictly for learning and assessment purposes.

# 

# The techniques and findings documented here must not be used against systems, networks, or applications without explicit authorization from their owners.

# 

# No patient records, credentials, database backups, or other confidential information should be published in this repository.

# 

# \## 👩‍💻 Author

# 

# \*\*Eleni Yigrem\*\*

# 

# Training: Networkwalks – Batch B084

