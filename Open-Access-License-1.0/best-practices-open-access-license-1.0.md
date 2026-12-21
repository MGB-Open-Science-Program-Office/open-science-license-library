# MGB Open Access License 1.0 Best Practice Guide

**Background**

Historically, the findings of academic research were published in scholarly journals that restricted access to readers with a university affiliation or who purchased individual articles. That system was expensive, limited access to institutions able to pay for subscriptions, and blocked broad redistribution and data mining without additional permission from the rightsholder.

Open access publishing was created as a direct response. Open access literature is defined as "digital, online, free of charge, and free of most copyright and licensing restrictions," and the Budapest Open Access Declaration's call for liberal licensing is widely recognized as the standard for making work truly open.

Research outputs today are not only articles and datasets. They increasingly include research software and trained AI and machine learning models, some of them built on patient data and capable of influencing patient care. The MGB Open Access License 1.0 (MGBOA) was written for that full range: it lets researchers share their work freely for research while giving Mass General Brigham a clear path to authorize commercial use, hosted deployment, and clinical use.

**What MGBOA Is**

Traditional copyright operates on the principle of "All rights reserved." Open access licenses modify copyright rather than replace it: the creator keeps some rights and waives others, such as the exclusive right to share the work.

MGBOA differs from Creative Commons licenses in three ways. It adds a non-commercial research restriction; it covers software, code, data, and AI and machine learning Models (including weights and related artifacts), not only text; and it sets clear rules for clinical use of Models. (Creative Commons itself recommends software licenses rather than its own licenses for code.)

The license rests on five principles:

1.	Free for research. Anyone may use, modify, and share the work for Permitted Purposes, without fees.
  
2.	Non-commercial. Selling, charging for, or building the work into a commercial product requires a separate agreement with MGB.
 
3.	Share back. Anyone who redistributes a modified version must first deliver the modifications to MGB and the designated repository.

4.	A commercial path through MGB. MGB keeps the right to license the work, including community contributions, on commercial terms.

5.	Clinical use under oversight. A Model may inform patient care only in research under an approved protocol with clinician review, or under a separate agreement with MGB.

**When to Use MGBOA**

MGBOA is well suited to:

•	trained AI and machine learning Models, including weights, released for research, where MGB wants to prevent independent commercialization or paid hosting;

•	clinical AI Models that MGB wants studied and validated by the research community, but not deployed in patient care without its agreement;

•	research software and Models that MGB, or an entity it authorizes, may later offer as a commercial or hosted service;

•	supplementary data, code, and materials accompanying publications, where non-commercial control matters.

Use a different license where:

•	The journal or funder requires a standard license. Many journals license articles only under Creative Commons, and some funders require CC BY. Use the required license for the article and reserve MGBOA for accompanying code, data, or Models.

•	The repository requires a standard license. Some data repositories accept only standard licenses (Dryad, for example, requires CC0).

•	The work should be freely reusable commercially. Use the MGB Open Source License.

•	The work must stay inside MGB. Use the MGB Inner Source License.

•	Even non-commercial redistribution of modified versions is a risk. Consider the MGB Source Available License.

**Key Terms**

Permitted Purposes are the uses the license allows. They cover two groups:

1.	non-commercial academic and research use, including internal research and education by non-profit, academic, and government institutions; and

2.	internal research and development by anyone, including scientists at pharmaceutical, device, and other for-profit companies, limited to reading, citing, and analyzing articles, data, and other materials (but not Models), as long as the materials are not redistributed or built into a product or service.

**Commercial Purpose is what the license reserves to MGB.** 

It includes:

•	any use or distribution for a fee or other consideration, including fees described as cost recovery, support, or access charges;

•	providing a product or service for consideration;

•	incorporating the materials, a Model, or a Derivative Model into a commercial product or service;

•	any use of a Model or Derivative Model by or for a for-profit company; and

•	billing for clinical care.

Research funding is not consideration. Grants from government agencies or non-profit organizations, and payments to a research site under a clinical trial agreement for a permitted clinical study, do not make the research commercial. An industry sponsor does not, by itself, make a study a use "for" a for-profit company.

Clinical Use is any use of a Model, a Derivative Model, or an Output to diagnose, treat, mitigate, or prevent disease in any individual, or otherwise to inform or direct a patient's care, including surgical planning, intraoperative guidance, and postoperative care. Clinical Use is not a Permitted Purpose, except as described under Models below.

Models are the parts of a release that make up an AI or machine learning model, such as architecture, code, parameters, and weights. Training data is licensed only if MGB expressly includes it in the release. Data used to train a Model but not released, including anything a Model may have memorized, is not licensed. Released data that came from a third party stays subject to that party's terms.

Distributing the work for a Commercial Purpose, or engaging in Clinical Use the license does not permit, immediately ends the Licensee's rights. Commercial distribution also exposes the Licensee to injunctive relief, damages, and attorney fees. An individual is personally liable only when acting on their own behalf; otherwise liability runs to the organization they act for. These limits bind Licensees only; they do not restrict MGB.

**Quick Reference: Activity	Allowed?**

A university or grant-funded lab uses a licensed dataset or Model in a study	Yes

A pharma or device scientist reads a licensed paper or analyzes a dataset for internal R&D	Yes, if the materials are not redistributed or built into a product

A company runs a licensed Model, including for internal R&D	No: requires a license from MGB

A researcher publishes segmentations or other Outputs from a Model	Yes

A non-profit lab fine-tunes a Model for its own study	Yes; share it back before distributing it

A researcher shares a modified dataset with collaborators	Yes, after sharing the modifications back

An IRB-approved study uses a Model, with a licensed clinician reviewing each Output	Yes; report serious adverse events to MGB within 30 days

An academic site runs an industry-sponsored trial of a Model under an IRB-approved protocol	Yes, if the study meets the Clinical Use conditions

A clinician uses a Model's Outputs to guide a patient's care outside a study	No: requires an agreement with MGB

A hospital uses a Model in care that it bills for	No: requires a license from MGB

Anyone tries to extract training data from a Model or re-identify patients	No, except security or privacy research reported to MGB

A free, attributed web demo of a Model, reported to MGB before launch	Yes

Charging any fee, including cost recovery, for access or hosting	No: requires a written agreement with MGB

Building the materials into a commercial product	No: requires a license from MGB

**Sharing Back**

A Licensee who redistributes the work with any modifications must first deliver a copy of those modifications (not merely a note describing them) to MGB and to the designated repository. Delivery can be made by depositing the modifications or by giving MGB a persistent, no-charge link, which suits large weight files. Removing data solely to comply with privacy law does not count as a modification. MGB may decline, or later remove, any contribution, including one it considers a risk to patient privacy.

This follows open journal guidance that the published Version of Record (VoR) be accurate, complete, and citable. Requests to change a published work are handled among the Licensee, MGB, and the journal, commonly for name changes, errors affecting indexability, concerns about validity or integrity, and corrections to supplemental materials and data.

**A Two-Tier Redistribution Structure**

The license distinguishes what Licensor may do with a delivered modification from what other recipients may do with it.

•	Licensor's rights. Licensor receives a perpetual, worldwide, royalty-free license, sublicensable through multiple tiers, to use, reproduce, modify, display, perform, and distribute the contribution, and to incorporate it into the materials on any terms, including terms that differ from MGBOA. This lets Licensor (and the journal or repository, where applicable) curate and redistribute the combined work, including in later commercial or non-commercial editions.

•	Other recipients' rights. Anyone who obtains a contribution from the designated repository receives it only for Permitted Purposes, with no right to sublicense.

•	Contributor's own rights. Delivering a modification does not narrow the contributor's own right to keep using, modifying, or distributing it, subject to the rest of the license.

**Contributor Assurances**

A Licensee who delivers a modification represents that (i) they have the legal right and authority to grant the licenses to Licensor and other recipients; (ii) to the best of their knowledge, the modification contains no patient or personal data unless properly de-identified under applicable law, including HIPAA; (iii) they have preserved all attributions, copyright notices, and third-party license terms; and (iv) if the modification is a Derivative Model trained on patient data, they have assessed it for memorization and re-identification risk as their institution's policies require. This is lighter than a formal Contribution Agreement, but it gives Licensor a baseline to rely on when incorporating community corrections, data, or Model updates.

**Attribution and Traceability**

Research AI from academic medical centers is widely reposted on GitHub, Hugging Face, and other repositories without notices anyone can find, so the institution that built it often cannot locate its own work. MGBOA 1.0 addresses this directly. Every distribution, including model weights shared on their own, must:

•	be accompanied by the license;

•	keep any persistent identifier or permanent link MGB provides, such as a DOI;

•	carry the NOTICE file's attribution notices in plain text that search and repository-indexing tools can read, in a NOTICE file, README, model card, or repository metadata; and

•	if the Licensee adds any terms of its own, use terms that do not conflict with the license, that expressly disclaim warranties and exclude liability on MGB's behalf, and that carry the license's patient data and Clinical Use notices.

Together with sharing back, these requirements let MGB find copies and derivatives by searching for its attribution text and identifiers.

**Models**

Section 7 applies whenever a release includes a Model. It keeps open weights useful for research while closing the routes by which a third party could commercialize them or put them into patient care without oversight.

**Derivative Models.**
A model created by fine-tuning, adapting (for example with LoRA or adapters), quantizing, pruning, or merging a Model is a Derivative Model. So is a model trained on a Model's outputs to replicate its functionality (distillation). Derivative Models are treated as modifications: they may be used and shared only for Permitted Purposes, must be shared back before distribution, and must carry the license, a statement that they are derived from the Model, the original NOTICE file or model card, and a statement that the Model is not cleared for clinical use. On Hugging Face and similar hubs, the derivation statement belongs in the repository's base-model metadata, so the Derivative Model appears in the original Model's model tree. A dataset made by modifying, annotating, selecting from, or combining licensed data is also a modification.

**Research analysis.**

The general ban on reverse engineering does not stop Licensees from inspecting, probing, benchmarking, auditing, or modifying a Model's weights for Permitted Purposes. The ban still protects any component MGB releases only in obfuscated, encrypted, or compiled form.

**Training data and re-identification.**

Licensees may not try to extract, reconstruct, or infer a Model's training data from the Model or its Outputs, or to re-identify anyone whose data was used to train it. The one exception is security or privacy research for Permitted Purposes that is promptly reported to MGB at OpenScience@mgb.org.

**Outputs.** 

Results produced by running a Model for Permitted Purposes, such as segmentations, labels, measurements, and images, are not licensed materials. Licensees may publish and share them, including in papers and datasets. Outputs may not be used to build a distilled copy of the Model outside the license, and Outputs generated through Clinical Use the license does not permit are not covered by this freedom.

**Clinical Use.**

Models have not been cleared, approved, or otherwise authorized by the FDA or any other regulator, and MGB makes no determination that any Model is suitable for clinical use. Clinical Use is allowed only:

•	as part of human-subjects research under a protocol approved by an institutional review board or equivalent ethics body, where Outputs are never the sole basis for a decision about a participant's care and a qualified, licensed clinician reviews each Output before it is used; or

•	under a separate written agreement with MGB.

**Safety reporting.**

A study using a Model under an approved protocol must notify MGB at OpenScience@mgb.org within 30 days of learning of any serious adverse event, or any Output error that contributed to a reportable safety event, that the protocol attributes to the Model. This gives MGB early warning of problems with its own Models.
Hosted Services. Running a Model as a web app, API, or software-as-a-service counts as distribution.

**Hosting scenario, Allowed?**

Free lab demo or community tool, with attribution, license link, and a "non-commercial research use only; not cleared for clinical use" notice, reported to OpenScience@mgb.org before it becomes publicly available	Yes

Any service charging users, including subscriptions or cost-recovery fees	No: requires a written agreement with MGB

Service run by or for a for-profit company	No: requires a written agreement with MGB

Service that clinicians use to guide patient care outside a permitted study	No: requires a written agreement with MGB

Free service running a Derivative Model that has not been shared back	No, until the Derivative Model is shared back

Users of a permitted hosted service must be bound by terms at least as protective as the license, including the Outputs rules. Those terms must expressly disclaim warranties and exclude liability on MGB's behalf, and carry the patient data and Clinical Use notices. MGB may require a hosted service to be suspended on 30 days' notice if it falls outside these conditions, creates a patient-privacy risk, or conflicts with training-data terms.

Upstream Data Terms. Models are often trained on third-party datasets that carry their own use agreements. Licensees must comply with any of those terms that apply to downstream users, and where they are stricter than MGBOA 1.0, they govern. Release teams should list every training dataset's terms and required citations in the model card.

**Restrictions and Risk Management**

No Commercial Use. MGBOA 1.0 is solely for Permitted Purposes. The restriction applies to all Licensees, including operators of hosted services and creators of Derivative Models; it does not limit Licensor's own rights to redistribute contributed modifications.

No Clinical Use Outside Oversight. Using a Model, Derivative Model, or Output in patient care outside an approved research protocol with clinician review, or a separate agreement with MGB, is a breach of the license. It ends the Licensee's rights immediately and triggers the indemnity described below.

No Implied Rights to Related Software or Other Intellectual Property. Nothing in MGBOA 1.0 grants rights to any invention, patentable subject matter, or patent, even where needed to use or distribute the work. Licensees are responsible for obtaining their own licenses to any third-party rights, at their own cost.

Patent Non-Assertion. MGBOA grants no affirmative patent license, but Licensor, Licensees, and Contributors covenant not to assert patent claims against one another over permitted Use of the materials, limited to claims necessarily infringed by the materials as delivered. The covenant is a promise not to sue, not a transfer of patent rights, and it ends automatically for any party that first brings a qualifying patent claim against another party. Researchers should treat it as protection against patent surprises within the user community, and route technology-transfer questions through their institution.

No Implied Warranties or Representations. To the maximum extent the law permits, the work is provided "as is," without warranty of any kind, including any warranty that a Model, Derivative Model, or Output is accurate, safe, or effective for Clinical Use. Deciding whether a Model or its Outputs are appropriate for an intended use rests with the Licensee, who assumes the risks of that use.

Limitation of Liability. To the maximum extent the law permits, MGB and its trustees, staff, and students are not liable for any damages, direct or indirect, under any legal theory, including negligence, strict liability, and product liability, and including damages arising from Clinical Use. The limit also covers anyone claiming through the Licensee. It appears in capital letters in the license so that it is conspicuous. It does not limit a Licensee's own liability to MGB.

Indemnification. A Licensee who uses the materials outside the Permitted Purposes, including Clinical Use the license does not permit, or who runs a hosted service in breach of the license, must defend and indemnify MGB against resulting third-party claims, including claims by patients. Licensees who follow the license never owe it. The obligation applies only to the extent the law governing the Licensee allows, so public institutions can accept the license.

Allocation of Responsibility. Each person or organization that uses, modifies, deploys, or distributes the materials, including MGB, is responsible for its own acts, including any Clinical Use. MGB takes no responsibility for anyone else's use.

No Trademark or Name License. MGBOA 1.0 does not permit use of Mass General Brigham's names or marks, or those of its trustees, staff, or students, except for reasonable and customary description of the origin of the work and reproduction of the NOTICE file.

Included Data; Personal Information. Licensees may have independent obligations under laws and policies on personal data and protected health information, and MGBOA 1.0, including its sharing-back, hosting, and patent provisions, does not excuse them. Anyone contributing modifications that touch patient data or PHI-derived model weights should confirm de-identification is complete and authorized before delivery. Operators of hosted services should consider whether users may upload PHI and what agreements that would require.

Termination. Rights end immediately for commercial use or Clinical Use the license does not permit. For any other breach, MGB gives written notice and the Licensee has 30 days to cure. Termination reaches only the data, materials, or Model the breach concerns, unless the breach concerns the license as a whole. After termination, a Model may still be used for up to 90 days where needed to complete care already under way or to move research participants safely to other care. The licenses to contributed modifications, the disclaimer, the liability limit, the indemnity, and the allocation of responsibility survive termination.

**Applying MGBOA 1.0**

Choose the license before release. Settle the license before the first public release. Changing terms afterward does not bind anyone who already received the work. MGB may publish later versions of MGBOA, but materials stay under the version they were released under unless MGB specifies otherwise.

Require acceptance before download. On Hugging Face, turn on gated access so users must accept MGBOA 1.0 before downloading a Model. Use an equivalent click-through for GitHub releases and MGB-hosted downloads. Courts readily enforce terms a user actively accepts, and MGBOA depends on its contract terms more than an open source license does.

Release notice. Place this notice immediately after the copyright notice in the release's LICENSE file, and in its NOTICE file or model card:

Copyright [YEAR] Mass General Brigham Incorporated.
Licensed under the MGB Open Access License 1.0.
Non-commercial research use only. Not cleared for clinical use.
Persistent identifier: [DOI]
Commercial and clinical licensing: OpenScience@mgb.org

Model card. 
For each Model, include:

•	the Model's name, version, persistent identifier, and intended research use;

•	its validation status and known limitations, with the statement that it is not cleared for clinical use (avoid describing it as safe or validated for patient care);

•	every training dataset, with its Upstream Data Terms and required citations, and which datasets, if any, are released;

•	the designated sharing location for Derivative Models;

•	the commercial and clinical licensing contact, OpenScience@mgb.org.

**Repository practice.**

1.	Store the license text as LICENSE (or LICENSE.md) in the repository root, and include it with every distribution.

2.	Publish the license text at a permanent location and link releases to it, so every release points to the terms it was released under.

3. Register a DOI (for example, through Zenodo) or another persistent identifier, and include it in the NOTICE file.

4. Where a release mixes components under different licenses (for example, permissive infrastructure code with MGBOA 1.0 weights), give each component its own LICENSE file and list them in a top-level manifest.

5. Before release, confirm the training-data rights for every Model and record them with the release. Keep patient data and data restricted by data use agreements out of the release.

6. Publish checksums for released weights, and periodically search GitHub and Hugging Face for the project's attribution text, identifier, and checksums.

   
Questions about applying MGBOA 1.0, commercial or clinical licenses, or hosted services that fall outside the license should go to OpenScience@mgb.org.

