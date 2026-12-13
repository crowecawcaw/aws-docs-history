

# Managed Conformance Pack Catalog for AWS Config

The Managed Conformance Pack Catalog provides details about the managed conformance packs that are available in AWS Config. Managed conformance packs are predefined collections of AWS Config rules that are created and maintained by AWS. For more information, see [How managed conformance packs work in AWS Config](managed-conformance-packs-how-it-works.md).

Each managed conformance pack includes AWS Config rules selected to help you evaluate your AWS resource configurations against the requirements or best practices represented by the pack. The catalog provides a description of each managed conformance pack and the AWS Config rules included in it.

**Important**  
Managed conformance packs provide a general-purpose compliance framework to help you evaluate the configuration of your AWS resources against security, operational, or compliance requirements. Managed conformance packs, including those related to compliance standards and industry benchmarks, aren't designed to ensure your compliance with a specific governance standard. They don't replace your internal compliance efforts or guarantee that you will pass a compliance assessment.

**Note**  
AWS Config automatically regionalizes managed conformance packs based on AWS Config rule availability. When you deploy a managed conformance pack to an AWS Region, only the rules in the pack that are supported in that Region are deployed. As a result, the rules deployed for a managed conformance pack can vary by Region.

**Managed conformance packs**
+ Security standards and control frameworks
  + [CIS Critical Security Controls v8 - Implementation Group 1 (IG1)](managed-cpack-cis-v8-ig1.md)
  + [CIS Critical Security Controls v8 - Implementation Group 2 (IG2)](managed-cpack-cis-v8-ig2.md)
  + [CIS Critical Security Controls v8 - Implementation Group 3 (IG3)](managed-cpack-cis-v8-ig3.md)
  + [ISO/IEC 27001:2022 - Annex A](managed-cpack-iso-27001-annex-a-2022.md)
  + [NIST SP 800-171 Rev. 2](managed-cpack-nist-sp-800-171-r2.md)
  + [NIST SP 800-53 Rev. 5](managed-cpack-nist-sp-800-53-r5.md)
+ Regulatory and compliance programs
  + [Cyber Risk Institute (CRI) Profile v2](managed-cpack-cri-profile-v2.md)
  + [Cybersecurity Maturity Model Certification (CMMC) 2.0 - Level 2](managed-cpack-cmmc-level-2.md)
  + [FedRAMP Rev. 5 - High Baseline](managed-cpack-fedramp-r5-high.md)
  + [FedRAMP Rev. 5 - Low Baseline](managed-cpack-fedramp-r5-low.md)
  + [FedRAMP Rev. 5 - Moderate Baseline](managed-cpack-fedramp-r5-moderate.md)
  + [Payment Card Industry Data Security Standard (PCI DSS) v4](managed-cpack-pci-dss-v4.md)
  + [SOC 2 - AICPA Trust Services Criteria](managed-cpack-soc-2-2023.md)
+ AI governance
  + [EU Artificial Intelligence Act (EU AI Act)](managed-cpack-eu-ai-act.md)
  + [ISO/IEC 42001:2023](managed-cpack-iso-42001-2023.md)
  + [NIST AI Risk Management Framework (AI RMF)](managed-cpack-nist-ai-rmf.md)
+ AWS best practices
  + [AWS Well-Architected Framework (WAF) v10](managed-cpack-aws-waf-v10.md)
  + [AWS Well-Architected Framework (WAF) v10 - Cost Optimization Pillar](managed-cpack-aws-waf-v10-cost-optimization.md)
  + [AWS Well-Architected Framework (WAF) v10 - Operational Excellence Pillar](managed-cpack-aws-waf-v10-operational-excellence.md)
  + [AWS Well-Architected Framework (WAF) v10 - Performance Efficiency Pillar](managed-cpack-aws-waf-v10-performance-efficiency.md)
  + [AWS Well-Architected Framework (WAF) v10 - Reliability Pillar](managed-cpack-aws-waf-v10-reliability.md)
  + [AWS Well-Architected Framework (WAF) v10 - Security Pillar](managed-cpack-aws-waf-v10-security.md)
  + [AWS Well-Architected Framework (WAF) v10 - Sustainability Pillar](managed-cpack-aws-waf-v10-sustainability.md)