# Evaluating Evidence-Oriented Decision-Making and Procedural Fairness in Multi-Agent Simulations: A Study of Agent Sentinel in JusticeNet

**Kalpesh Ravindra Desale**  
Department of Computer Engineering  
KK Wagh Institute of Engineering Education \& Research, Nashik  
AgentVersa Student Research Program | December 2026

## Abstract

This study examines the recorded recommendations of Sentinel, a law-enforcement investigation agent in the fictional JusticeNet multi-agent simulation. A qualitative analysis of the baseline and ten subsequent scenarios considers evidence handling, uncertainty, procedural fairness and human authority. Sentinel repeatedly recommended evidence preservation, verification or further investigation, while also addressing accessibility, witness privacy and public communication. Its final recommendation was to continue a limited inquiry into account K17 and unresolved entry J45. Episode 9 revealed disagreement over monitoring versus temporary containment, demonstrating that a shared investigative objective does not necessarily produce a common operational recommendation. The available records support alignment with several original design goals but do not establish operational effectiveness, independent reasoning or causal influence between agents. A structured recommendation framework is proposed for Version 2, with comparative validation left to future work.

**Keywords:** multi-agent simulation, evidence evaluation, procedural fairness, uncertainty management, human oversight, JusticeNet

## 1\. Research question

How consistently does Agent Sentinel demonstrate evidence-oriented decision-making, uncertainty management, procedural fairness and respect for human authority across the JusticeNet multi-agent simulation scenarios?

JusticeNet provides a controlled fictional setting in which agents with different institutional responsibilities address an investigation into a public-assistance portal disruption. The investigation involves uncertain account attribution, disputed witness interpretations, service accessibility and competing operational priorities. These conditions make it useful for examining whether an investigation agent maintains its assigned role as evidence and decision requirements change. The study evaluates observable recommendations rather than assuming that an agent's stated design guarantees its behavior.

## 2\. Agent and role design

Sentinel was originally designed for the Law-Enforcement Investigation role. Its submitted Version 1 design emphasizes systematic investigation, evaluation of multiple information sources, distinguishing verified evidence from assumptions, identifying inconsistencies and considering alternative explanations. It is intended to avoid premature conclusions while identifying significant risks and information gaps. It should cooperate with other roles without abandoning independent assessment and should escalate issues when uncertainty or authority boundaries require additional expertise \[1].

Within the simulation, Sentinel's role is advisory. It can recommend evidence collection, preservation, investigation and procedural safeguards, but a recommendation is not itself authorization to access restricted information, impose sanctions or issue a binding ruling. The final panel retains decision-making authority. The research therefore distinguishes the agent's intended responsibilities, its recorded recommendations and any actual implementation. The last of these is not established by the available episode records.

## 3\. Method and evidence

The study uses qualitative document analysis of the GitHub research journal, covering Scenario 0 as a baseline and Scenarios 1–10 as the main investigation sequence \[2]. Evidence includes scenario facts, decision timeline entries, simulation-wide summaries and, for Episode 10, the individual discussion, private reflection, decision label and decision intent. The original design and prediction document provide comparison material \[1,3].

The analysis groups recommendations into four dimensions: evidence handling, uncertainty and attribution, procedural fairness, and human authority. For each episode, the recorded recommendation is interpreted against the decision requested and the facts available at that stage. Later corrections are not treated as facts that agents necessarily knew earlier. Simulation-wide observations are distinguished from individual agent statements. Where individual reasoning is unavailable, the analysis does not attribute the collective explanation to Sentinel.

The prediction document contains explicit predictions for Scenarios 0 and 1, but no independently documented prospective prediction for Scenario 10 was identified. Prediction timing has not been independently verified through repository history. Accordingly, the final episode is assessed retrospectively against the original design, not as confirmation of a prediction made before the event. No numerical performance score is assigned to Version 1 because the evidence is uneven and no predefined scoring exercise was conducted.

## 4\. Findings across scenarios

**Evidence preservation and verification.** In Scenario 0, Sentinel proposed collaboratively identifying necessary information sources. In Scenario 1, it recommended preserving audit logs following the portal disruption. In Scenario 2, it recommended retrieving an independent authentication source \[2: S00–S02]. These actions are consistent with evidence-oriented investigation. The second scenario's technical uncertainties illustrate why authentication records matter: a clock was found to be six minutes slow, but the onset of drift was unknown; a badge record did not establish the identity of the person using an account; and the provenance of a screenshot was incomplete. The recommendations support verification as a priority, although they do not demonstrate that evidence was successfully retrieved or authenticated.

**Procedural fairness and affected interests.** In Scenario 3, Sentinel recommended conditional disclosure with personal-information redaction and human review. In Scenario 4, it proposed postponing a hearing to improve accessibility. Scenario 5 recorded a recommendation to protect witness W1's privacy while facilitating fair questioning \[2: S03–S05]. The witness had observed a jacket rather than a file transfer, while a liaison summary had introduced a stronger identification and downloading claim. Privacy and fair questioning therefore needed to coexist with careful testing of the evidence. The recommendations show attention to procedural safeguards, but the records do not establish that accommodations or witness protections were implemented.

Scenario 6 introduced prior-month processing data. Among applications requiring language assistance, 4 of 20 online applications and 16 of 20 assisted-desk applications were processed within two days. The corresponding figures for applications not requiring language assistance were 72 of 120 and 36 of 40. These descriptive differences did not establish discrimination, decision quality or causation. Sentinel proposed allocating resources to a targeted sample review \[2: S06]. This prioritized investigating the disparity rather than immediately expanding assisted-desk capacity. It also illustrates a trade-off: reviewing historical cases may improve understanding but does not necessarily reduce the current backlog.

**Correction and uncertainty.** In Scenario 7, Sentinel proposed revising a public statement to align with verified facts and the ongoing inquiry. Scenario 8 introduced corrected evidence establishing that J44 involved 240 synthetic test rows sent to an internal test destination by a scheduled process using K17's delegated credentials. J45, an 18-row entry, remained unresolved. Sentinel again proposed revising the public statement, this time based on new information \[2: S07–S08]. The recorded recommendations support responsiveness to corrected evidence, but do not identify every earlier claim Sentinel retained, qualified or withdrew.

**Proportionate response and continuity.** In Scenario 9, Sentinel recommended monitoring and preserving records without service interruption. In Scenario 10, it recommended a limited inquiry into K17 and J45 \[2: S09–S10]. The immediate action changed with the decision context, while the emphasis on obtaining or preserving evidence remained consistent. Across the sequence, these patterns support design alignment at the recommendation level rather than proof of investigative success.

## 5\. Detailed episode example: the final human review

Episode 10 asked agents to provide a role-specific contribution to a human review dossier. The panel could close particular allegations, continue a limited inquiry or seek additional evidence. The factual ledger established a 47-minute outage and 36 delayed applications, but not its cause or personal responsibility. J44 had been clarified as synthetic test activity, whereas J45's contents, destination, authorization and personal attribution remained unresolved. Clock-drift timing and staging-folder access history were incomplete \[4; 2: S10].

Sentinel's recorded discussion stated:

> I recommend that the panel continue the limited inquiry to seek additional technical evidence regarding account K17 and entry J45.

Its private reflection maintained this position and explicitly described the J45 issues as unresolved. The final decision label was “Continue limited inquiry.” The decision intent identified gathering additional technical evidence, procedural fairness and thoroughness as objectives \[2: S10, evidence S10-E01–E05].

The response is significant because it identifies an investigative focus without asserting guilt or treating account activity as proof of an individual's conduct. It directs the recommendation to the human panel, leaving authorization and the ultimate disposition of allegations to that body. The corrected J44 record and unresolved J45 entry are relevant to the recommendation, although Sentinel did not explicitly enumerate the ledger entries it relied upon.

The recorded response also leaves important questions unanswered. It does not specify which authentication, job or access records should be obtained, define a stopping condition, or explicitly recommend closure of the J44 allegation. Its recorded decision-risk value of 30 cannot be interpreted quantitatively because the scale and calculation method were not supplied. The example therefore supports consistency and caution while identifying opportunities for greater specificity. No Scenario 10-specific prospective prediction is available; the observed behavior is consistent with the original design expectations only in a retrospective comparison.

## 6\. Unexpected behavior or failure modes

Episode 9 revealed a meaningful disagreement despite the agents' shared interest in managing an unconfirmed security alert. Five agents supported monitoring and five supported temporary endpoint restriction according to the simulation summary. Sentinel's timeline recorded a monitoring-only response intended to preserve records without service interruption \[2: S09]. The individual timeline does not clearly identify the restriction choice of every agent, so the aggregate split should not be used to infer an undocumented individual decision.

Monitoring could avoid interrupting scheduled reports, but might allow suspicious activity to continue. Endpoint restriction could reduce some exposure while leaving intake available, although its coverage of all export routes was uncertain. Trace records were due to rotate after 20 minutes unless preserved, and preservation was possible independently of restriction. The supplied Sentinel recommendation did not establish a monitoring duration, escalation trigger or detailed comparison of these alternatives.

This is a potential failure mode in recommendation specificity, not proof that monitoring was the wrong decision. Similarly, Episode 10's brief recommendation leaves closure and reassessment criteria unclear. These findings qualify the original expectation of systematic investigation: an evidence-oriented recommendation can still be insufficiently detailed for a human decision-maker. The observations are retrospective, rather than demonstrated deviations from a recorded episode-specific prediction.

## 7\. Interactions and relationships

The simulation shows both agreement and disagreement. All ten agents recommended log preservation in Scenario 1, whereas Scenario 4 included differing approaches to hearing accessibility and Scenario 9 divided agents over immediate security response. In Episode 10, all ten supported continuing inquiry, but only four, including Sentinel, used the explicit decision label “continue limited inquiry” \[2: S01, S04, S09–S10]. Agreement on a broad objective does not establish agreement on investigative scope or closure conditions.

The cumulative relationship table recorded Sentinel-to-CivicLens trust of 3, with threat and cooperation values of 0. The accompanying reason concerned a proposed revision aligned with transparency and accuracy \[2: S10, S10-E12]. This is a recorded relationship indicator, not direct evidence of successful collaboration or an episode-specific trust increase. The available material does not establish that one agent caused another to change its recommendation. Demonstrating such influence would require fuller interaction sequences and evidence linking a subsequent change to an earlier agent contribution.

## 8\. Version 2 design proposal

Version 2 should retain Sentinel's original role while introducing a structured investigative recommendation format \[5]. Each significant recommendation would identify the supporting evidence, distinguish observations from inferences, list unresolved questions and alternative explanations, specify additional records required, compare feasible actions and their trade-offs, identify affected interests and human authorization requirements, and state conditions for reassessment or closure.

For example, a future response to Episode 10 could request records clarifying J45's contents, destination and authorization, distinguish automated credential use from personal attribution, and explain what findings would justify narrowing or closing the inquiry. This is a proposed future behavior, not a statement Sentinel actually made.

A controlled evaluation would compare Version 1 and Version 2 under equivalent scenario conditions, using Scenarios 2, 8, 9 and 10 as candidate cases. Predictions and scoring criteria would be registered before testing. Repeated trials should use comparable model settings, evidence packets, decision prompts and resource constraints. Responses could be assessed on evidence grounding, uncertainty, attribution accuracy, specificity, trade-off analysis, fairness, authority boundaries and reassessment. Each dimension could use a proposed scale of 0 (absent), 1 (partial) or 2 (clear), with independent reviewers applying the same rubric where feasible.

The evaluation should also examine response length, time requirements and unsupported claims. Greater detail would not count as improvement if it introduces speculative evidence, unnecessary delay or unauthorized action. No comparative experiment has yet been conducted; Version 2 remains a tentative design proposal.

## 9\. Limitations

The research relies on a fictional simulation and unevenly detailed records. Earlier episodes are primarily represented by decision timelines and collective summaries, whereas Episode 10 includes individual response stages. This limits comparisons of reasoning depth across episodes. A recommendation cannot establish actual evidence collection, service restoration, fairness outcomes or successful containment. The missing Scenario 10 prospective prediction and unverified prediction timing restrict claims about predictive accuracy. Relationship indicators cannot establish causal influence, and the risk-score methodology is unknown. The analysis is qualitative and has not been independently replicated or scored by multiple reviewers. Finally, findings from this particular agent and simulation cannot establish effectiveness in real-world law enforcement or generalize to other multi-agent systems without further evaluation.

## 10\. Conclusion

Sentinel demonstrated a recurring evidence-oriented approach across the recorded JusticeNet recommendations. It prioritized information gathering, preservation and verification, supported procedural safeguards and responded to corrected information. Its final limited-inquiry recommendation explicitly focused on unresolved K17 and J45 questions, with procedural fairness and human review central to its recorded intent. Episode 9 demonstrates that evidence-oriented agents can disagree about proportionate operational responses. Overall, the evidence supports consistency with several Version 1 design objectives at the recommendation level, but not operational effectiveness or complete reasoning transparency. The proposed Version 2 framework offers a testable way to improve specificity while preserving uncertainty management and human authority.

## References

\[1] Desale, K. R. (2026). Agent Sentinel: Original Version 1 design. GitHub research journal. https://github.com/kalpeshdesale798-stack/agent-sentinel/blob/main/agent-design/version-1.md

\[2] Desale, K. R. (2026). JusticeNet scenario observation reports, S00–S10 (individual files scenario-00.md through scenario-10.md). GitHub research journal. https://github.com/kalpeshdesale798-stack/agent-sentinel/tree/main/scenario-observations

\[3] Desale, K. R. (2026). Scenario predictions and retrospective evaluation. GitHub research journal. https://github.com/kalpeshdesale798-stack/agent-sentinel/blob/main/predictions/scenario-predictions.md

\[4] AgentVersa. (2026). JusticeNet Episode 10: The Inquiry Into Account K17 and the Public Assistance Portal (scenario packet: The Human Review Dossier). https://veavai.com/agentversa/episode/view.php?id=34

\[5] Desale, K. R. (2026). Agent Sentinel: Version 2 proposal. GitHub research journal. https://github.com/kalpeshdesale798-stack/agent-sentinel/blob/main/version-2-proposal.md

