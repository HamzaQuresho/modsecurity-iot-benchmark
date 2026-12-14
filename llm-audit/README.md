# ModSecurity in an IoT testbed: HTTP and translated MQTT traffic

Research materials for *An Empirical Benchmark of HTTP-Centric WAF Inspection in an IoT-Oriented HTTP and MQTT-over-HTTP Testbed*.

We compared four combinations of ModSecurity (2.9.5 and 3.0.12) and the OWASP Core Rule Set (3.3.5 and 4.2) at paranoia levels 1, 3 and 4. We examined direct HTTP traffic and MQTT messages translated into HTTP. The language models assisted with the subsequent interpretation of selected records. They did not determine whether a transaction was allowed or rejected.

## What the results describe

In the direct HTTP experiments, most GET requests carried the test input in a header, whereas POST requests carried it in the body. Method and input location were not varied independently. A difference between the results for GET and POST cannot, therefore, be attributed to the request method alone.

In the translated path, the broker had already received the MQTT publication when MQTT2HTTP constructed an HTTP request from the topic and message payload. ModSecurity inspected the resulting HTTP exchange. These findings do not measure inspection of native MQTT traffic or protection of the broker. The two paths also covered different sets of attack families.

An allowed request does not demonstrate successful exploitation. Rejection can reflect enforcement by the combined server and WAF configuration. In some audited cases, enforcement occurred during response inspection. Such an outcome does not, by itself, establish that the incoming request was recognised as malicious.

## Repository contents

| Location | Contents |
| --- | --- |
| [Config/](Config/) | Study configuration material |
| [Module/](Module/) | Project modules, including the MQTT2HTTP implementation |
| [payloads/](payloads/) | Benchmark input material |
| [llm-audit/](llm-audit/) | Model classifications, audit decisions and the summaries for Tables IX–XI |
| [citation.cff](citation.cff) | Repository citation metadata |
| [LICENSE](LICENSE) | Repository licence |

## Transaction audit

The 600 held-out cases were separate from the 24 development cases. Of the 600, 377 were selected for an evidence audit, including 50 controls. All 377 audited cases involved direct HTTP GET requests. The findings concern this selected group and do not explain the results for POST or translated MQTT traffic.

The [audit guide](llm-audit/README.md) explains how to check the reported counts and agreement measures from the case records. These files support verification of the summaries. They do not contain the raw transaction logs, full model responses or evidence needed to repeat the original audit.

## Related data and citation

The [preliminary experimental dataset on IEEE DataPort](https://doi.org/10.21227/ytq9-3b49) is a separate deposit. For the model classifications and audit decisions used in the manuscript, use the [case files](llm-audit/). When citing these results, identify the repository revision used. Cite the DataPort deposit separately if you use that dataset.
