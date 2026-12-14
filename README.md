
# Empirical Evaluation of ModSecurity with OWASP CRS in IoT-like Deployments

1. Research materials for *A Comprehensive Evaluation of ModSecurity WAF against Emerging Application Layer Threats in IoT Systems*.
2. Research materials for *An Empirical Benchmark of HTTP-Centric WAF Inspection in an IoT-Oriented HTTP and MQTT-over-HTTP Testbed*. [updated with LLM-assisted forensics]

We compared four combinations of ModSecurity (2.9.5 and 3.0.12) and the OWASP Core Rule Set (3.3.5 and 4.2) at paranoia levels 1, 3 and 4. We examined direct HTTP traffic and MQTT messages translated into HTTP. The language models assisted with the subsequent interpretation of selected records. They did not determine whether a transaction was allowed or rejected.

This repository provides the artifacts required to reproduce an empirical evaluation of ModSecurity with the OWASP Core Rule Set (CRS) in an IoT-like deployment. The evaluation covers conventional HTTP traffic as well as MQTT-originated payloads that are translated into HTTP requests prior to inspection. The goal of this work is to establish a systematic empirical baseline, identify detection blind spots, and derive evidence-based implications for Web Application Firewalls (WAFs) in IoT environments.

The repository accompanies a research manuscript submitted to an international security journal and is intended to support reproducibility, transparency, and further research.

---

## Inspection Boundary

The inspection boundary in this study is explicitly defined at the HTTP layer. HTTP traffic is inspected directly by ModSecurity, while MQTT traffic is first translated into HTTP POST requests using a custom MQTT2HTTP translation module before inspection.

As a result:
- ModSecurity inspects only HTTP request structures, headers, and payloads.
- Native MQTT protocol elements are **outside the inspection boundary** and are not analyzed.

Specifically, the following MQTT components are **not in scope**:
- Control packet types (CONNECT, SUBSCRIBE, PUBLISH, etc.)
- Quality of Service (QoS) levels
- Retain flag etc.

References to “MQTT-related attacks” in this repository denote attacks whose payloads originate from MQTT messages but are evaluated solely through their translated HTTP representations.



---

## What the results describe

In the direct HTTP experiments, most GET requests carried the test input in a header, whereas POST requests carried it in the body. Method and input location were not varied independently. A difference between the results for GET and POST cannot, therefore, be attributed to the request method alone.

In the translated path, the broker had already received the MQTT publication when MQTT2HTTP constructed an HTTP request from the topic and message payload. ModSecurity inspected the resulting HTTP exchange. These findings do not measure inspection of native MQTT traffic or protection of the broker. The two paths also covered different sets of attack families.

An allowed request does not demonstrate successful exploitation. Rejection can reflect enforcement by the combined server and WAF configuration. In some audited cases, enforcement occurred during response inspection. Such an outcome does not, by itself, establish that the incoming request was recognised as malicious.

---

## Included Artifacts

This repository includes:
- The MQTT2HTTP translation module used to convert MQTT payloads into HTTP POST requests.
- ModSecurity configuration files and OWASP CRS versions evaluated in the study.
- Enabled CRS rule lists for each experimental configuration.
- Curated attack payload lists grouped by attack category.
- Scripts to reproduce experiments and compute evaluation metrics.

---

## Payload Sources and Handling

Attack payloads were curated from established penetration-testing frameworks and publicly available security datasets, as detailed in the accompanying paper. For each attack category, payloads were drawn from one or more sources and deduplicated where overlaps occurred across sources.

Certain attack classes (e.g., Local File Inclusion and Path Traversal) may exhibit inherent payload similarity due to shared exploitation patterns.

Payload insertion points follow realistic attack vectors:
- HTTP GET requests: payloads injected into the request line.
- HTTP POST requests (including translated MQTT messages): payloads injected into the request body.

Where redistribution of certain payloads is restricted, only metadata or sanitized equivalents are provided.

---

## Integration with External Dataset (IEEE DataPort)

This repository integrates an externally published fuzzing dataset generated using the OWASP ZAP proxy. The dataset contains payloads and corresponding response codes obtained from automated fuzzing experiments.

The full dataset is publicly available via IEEE DataPort:
[[IEEE DataPort DOI or URL](https://ieee-dataport.org/documents/preliminary-fuzzing-dataset-iot-application-layer-security-evaluation-using-modsecurity)]

Within this repository, the dataset is referenced for:
- Cross-validation of detection behavior
- Comparative analysis of fuzzing-derived payloads versus curated attack payloads
- Supplementary evaluation of resource exhaustion and buffer overflow scenarios


---

## Reproducibility

To reproduce the experiments:
1. Set up the environment as described in `https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5939725`.
2. Configure ModSecurity and CRS using the files in `Config/`.
3. Run the experiment orchestration thorugh translation scripts in `module/`.
4. Compute detection metrics and confidence intervals.


---

## Repository contents

| Location | Contents |
| --- | --- |
| [Config/](Config/) | Study configuration material |
| [Module/](Module/) | Project modules, including the MQTT2HTTP implementation |
| [payloads/](payloads/) | Benchmark input material |
| [llm-audit/](llm-audit/) | Model classifications, audit decisions and the summaries for Tables IX–XI |
| [citation.cff](citation.cff) | Repository citation metadata |
| [LICENSE](LICENSE) | Repository licence |

---



## Transaction audit

The 600 held-out cases were separate from the 24 development cases. Of the 600, 377 were selected for an evidence audit, including 50 controls. All 377 audited cases involved direct HTTP GET requests. The findings concern this selected group and do not explain the results for POST or translated MQTT traffic.

The [audit guide](llm-audit/README.md) explains how to check the reported counts and agreement measures from the case records. These files support verification of the summaries. They do not contain the raw transaction logs, full model responses or evidence needed to repeat the original audit.

---


## Related data and citation

If you use this work, please cite it using the metadata provided in `CITATION.cff`.

The [preliminary experimental dataset on IEEE DataPort](https://doi.org/10.21227/ytq9-3b49) is a separate deposit. For the model classifications and audit decisions used in the manuscript, use the [case files](llm-audit/). When citing these results, identify the repository revision used. Cite the DataPort deposit separately if you use that dataset.

---


## License 

This repository is released under the specified license in the `LICENSE` file.





