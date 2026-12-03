# Ban on Torture: the UN Convention against Torture Regime, Prevention Visits and Victim Redress

- Date: 2026-12-04 02:08 (Asia/Shanghai)
- Field: Peace
- Status: Open — institutional review, NOT an established conclusion

## Background

Torture is treated as an absolute prohibition under modern international human rights law. The relevant norms evolved from declaratory clauses to a dedicated convention and then to a preventive oversight regime:

- Article 5 of the Universal Declaration of Human Rights and Article 7 of the 1966 International Covenant on Civil and Political Rights both prohibit torture and other cruel, inhuman or degrading treatment or punishment.
- The Convention against Torture and Other Cruel, Inhuman or Degrading Treatment or Punishment (CAT / UNCAT) was adopted by the UN General Assembly on 10 December 1984 and entered into force on 26 June 1987. It sets standards for States parties to prevent, suppress and prosecute acts of torture and to provide redress to victims.
- The oversight body established under the convention is the UN Committee against Torture, composed of 10 independent experts. Its functions include reviewing periodic reports of States parties, issuing general comments, and examining relevant communications.
- The Optional Protocol to the Convention (OPCAT) was adopted by UN General Assembly resolution 57/199 on 18 December 2002. Its approach shifts from ex post accountability to ex ante prevention: it requires States parties to establish National Preventive Mechanisms (NPM) that conduct regular visits to places of deprivation of liberty, and it establishes the Subcommittee on Prevention of Torture (SPT).
- The convention now has a large number of States parties (the reported count changes as accessions continue: 174 reported in 2024, 175 reported in 2025), and it is one of the core UN human rights treaties. China signed it on 12 December 1986 and it entered into force for China on 3 November 1988.

The Nobel Peace Prize has repeatedly recognized individuals and organizations advancing human dignity and opposing oppression and violence. The ban on torture, together with its prevention and redress institutions, can be reviewed as a continuously followed theme on the peace and human rights track.

## Proposition

This topic belongs to international law and human rights institutions; there is no mathematical proposition that can be formally proved in Lean 4. The open institutional question can be stated as:

> How can independent, accountable, repeatable visiting and victim-redress mechanisms be established across all places of detention, so that the treaty-level prohibition is translated into enforceable and verifiable domestic safeguards?

This repository therefore sets no Lean proof goal (there is no Topic.lean file).

## Expected Contribution

- Map the institutional line from declaratory clauses to a dedicated convention and then to preventive visiting mechanisms.
- Distinguish the ex post accountability path (convention oversight, report review, redress) from the ex ante prevention path (national preventive mechanisms, regular visits).
- Provide a traceable baseline of treaty texts, institutional functions and dates for later comparative study.

## Limits and Risks

- This repository is an institutional review based only on public sources; it does not evaluate or conclude on the practice of any country.
- Figures such as the number of States parties and the composition and terms of the committee change over time and with accessions; the UN official source should be treated as authoritative when citing.
- Domestic implementation and the actual operation of oversight mechanisms vary across countries; public sources are insufficient for a blanket judgment.
- This topic takes no position on any sitting political figure or on any specific country case.

## Honesty Boundary (must read)

- "Nobel-track candidate" is a topic selection based on public visibility, social influence and established institutional contribution. It is NOT a prediction of a Nobel award, and it does not mean this repository produces original legal, human-rights or policy conclusions.
- No Lean toolchain or Mathlib cache is installed in the cloud runtime; even with the engineering skeleton retained, `lake build` is NOT guaranteed to pass. This peace-themed topic sets no `sorry` proof goal.
- This repository does not store or write any account credentials, token or password.

## References

- Chinese text of the Optional Protocol to the Convention against Torture (GA resolution 57/199, adopted 2002-12-18): https://www.humanrights.cn/2002/12/18/88fcdaa61e6c40cc9667728812bc207b.html
- Ministry of Foreign Affairs of China: list of international conventions joined by China (CAT signature and entry-into-force dates): https://www.mfa.gov.cn/web/ziliao_674904/tytj_674911/tyfg_674913/200303/t20030324_9867259.shtml
- Forty years of the UN Convention against Torture: committee composition, number of States parties and oversight functions (report 2024-08): http://m.toutiao.com/group/7403172167212352054/
- 20th session of the CAT Conference of States parties and Committee against Torture election, scale of States parties (report 2025-12): https://m.thepaper.cn/newsDetail_forward_32111121
- Re-election of the Chinese member of the Committee against Torture, committee functions and China's periodic reports (report 2025-10): http://m.toutiao.com/group/7556660867937403430/

## Repository Structure

- `README.md`: Chinese abstract and institutional review.
- `README.en.md`: English abstract, aligned section by section with the Chinese version.
- `lakefile.toml`: Lean engineering skeleton (default target NobelDaily).
- `lean-toolchain`: Lean toolchain version declaration.
- `.gitignore`: ignore Lean build artifacts.
- `CHANGELOG.md`: version changelog (bilingual).
- Note: the peace/law topic has no formally provable mathematical object; `Topic.lean` is omitted by convention.

## License

This repository is licensed under Apache License 2.0. The texts and review are for research reference only and do not constitute legal advice.
