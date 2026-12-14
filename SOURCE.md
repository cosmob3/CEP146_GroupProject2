# Impact on Developers
## What should developers need to know?
Cryptographic flaws on the internet are of high concern for developers since most of their programs and solutions rely on the internet; therefore, this AI discovery may require developers to take immediate action to protect all the data that their programs are processing.

Officially, on December 2, 2026, the National Security Agency (NSA) announced an acceleration of the transition to post-quantum cryptography to protect National Security Systems, suggesting that "Delaying modernization exposes sensitive information, increases costs, and disrupts critical mission systems" (NSA, 2026). However, this transition suggestion began in 2016 when the National Institute of Standards and Technology (NIST) started developing new standards, and published three Post-Quantum Cryptography standards in 2024, when they suggested that industries and developers should start migrating their software to them.

According to Brian Fox, "What changed this week isn't that cryptography suddenly became unsafe. It's that governments and technology companies are more urgently telling organizations to get ready for what comes next" (Sonatype, 2026).

It is important to mention that, at the moment, businesses such as Amazon, Apple, Anthropic, and Microsoft, among others, align with the idea of an urgent migration to NIST's post-quantum standards.

Nevertheless, developers should consider that it has not yet been specified which specific cryptographic systems are affected, and that the announcement is a suggestion for preparation and modernization rather than a confirmation of active internet flaws.

## Next Steps...
- ***Document cryptographic usage***
Identify which applications or services depend on cryptographic algorithms.
- ***Set a priority level***
Analyze all the documentation and identify which parts need more attention. Evaluate to what extent confidentiality is affected and consider the complexity of migrating to post-quantum cryptography.
- ***Familiarize yourself with the new Post-Quantum Cryptography (PQC) standards***
Check for compatibility, test implementations in a controlled environment, and consider all the requirements needed to have a successful migration.
- ***Efficient design***
When migrating to post-quantum cryptography, consider choosing algorithms that are easy to update and are not hard-coded, to make other future transitions effortless.

**NOTE**: Other possible actions can be found in the "Immediate Actions to Push Toward Post-Quantum" document, where suggested steps that organizations can follow are listed, such as replacing certificates, PKI, and code signing, standing up PQC certificate authorities and roots of trust, and upgrading software to enable PQC: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF


## References

Sonatype. (December 04, 2026). AI, Cryptography, and the Post-Quantum Transition: What Software Teams Should Know. sonatype. https://www.sonatype.com/blog/ai-cryptography-and-the-post-quantum-transition

NSA. (December 02, 2026). NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems. NSA. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
