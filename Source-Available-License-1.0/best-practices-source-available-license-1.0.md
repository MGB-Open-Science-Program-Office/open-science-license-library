#  MGB Source Available License 1.0 Best Practices Guide

Source-Available and Open-Source describe different approaches to software distribution and use. The main difference between the two is the degree of freedom granted to Licensees regarding the usage, modification, and distribution of the software's source code, Data, and other Model Materials, including trained AI Models and their weights.

**Use Case**

MGB 1.0, in contrast to MGBSA 1.0, generally adheres to the established set of Open Source principles that ensure a high degree of freedom. Software licensed under MGB 1.0 can be freely used for any purpose, and open source licenses must comply with criteria such as source code availability, free redistribution, and the allowance of modifications and derived works. Thus, while Open Source licenses are frequently seen as participatory, in that any Contributor can propose a change, and other developers (Maintainers) have permissions (Commit Access) to edit Projects, Source Available licenses make the source code available to view and to use for research, but not to build on publicly. MGBSA 1.0 gives Licensees the right to use and privately modify the code, Data, and Models for non-commercial research, and to share unmodified copies for the same purpose. It gives them no right to share their changes, host the work for others, or use it in patient care.

Although many authors claim little to no difference between SA and OS models, these diverging approaches may have a greater effect down the line than mere anti-competition. For example, say the authors make a large negative change to a software's pricing model or development direction which negatively impacts its user-base. In an open source scenario this can provide the opportunity for a fork (or redistribution) if there's enough user demand. A new business can be formed around the use-case the software is already suited for, whereas MGBSA 1.0 significantly hinders forking efforts for anyone but the author. That now includes the AI-era versions of a fork: fine-tuned or distilled copies of a Model, adapters, and web services running a modified Model.

MGBSA 1.0 is MGB's most restrictive research license. Choose it when even non-commercial redistribution of modified versions is too risky, for example for high-value, early-stage, or sensitive clinical Models. Where the community should be able to share improvements for research, the MGB Open Access License (MGBOA 1.0) is the better fit; where the work should be freely reusable, including commercially, use MGB 1.0.

It is important to note that public GitHub repositories CANNOT disable forking, or block bots that scan new GitHub commits. On Hugging Face, release MGBSA Models through gated access, so users must accept the license, and identify themselves and their institution, before downloading. Please consult with your Innovation Licensing Manager and consider a non-open science approach regarding the distribution of proprietary intellectual property.

**Foundational Summary**

MGBSA 1.0 allows users to access the source code, Data, and Models and to use and modify them for non-commercial research, but it imposes restrictions on how the software can be used (non-commercially, and not in patient care), modified (privately only), redistributed (unmodified copies only), or hosted (only with MGB's written approval). The goal of MGBSA 1.0 is to limit commercial activities and prevent forking, while still allowing researchers to access, study, and audit the source code, Data, and Materials.

**Key Terms**

• Permitted Purposes: non-commercial, non-revenue generating academic and research purposes, including internal research and education by non-profit, academic, and government institutions. Permitted Purposes do not include any Commercial Purpose, any Clinical Use, quality-improvement programs, or operational deployment in a care setting.

• Commercial Purpose: any use or distribution for a fee or other consideration (including cost-recovery, support, or access charges), any product or service provided for consideration, any use of a Model by or for a for-profit company, and any use in clinical care that is billed. Research grants from government agencies and non-profit organizations do not count as consideration.

• Clinical Use: any use of a Model, a modified Model, a Derivative Model, or an Output to diagnose, treat, or prevent disease, or otherwise to inform or direct a patient's care, including surgical planning, intraoperative guidance, and postoperative care.

• Derivative Model: a model created by fine-tuning, adapting (for example with LoRA or adapters), quantizing, pruning, or merging a Model, or a model trained on a Model's Outputs to replicate it (distillation).

• Hosted Service: making a Model, Derivative Model, or Data available for others to use remotely, such as through a web app, API, or software-as-a-service, whether or not a copy changes hands.

• Outputs: results produced by running a Model, such as segmentations, labels, measurements, predictions, and images.

• Models: the parts of a release that make up an AI or machine learning model. Training data is licensed only if MGB expressly includes it in the release. Unreleased training data, including anything a Model may have memorized, is not licensed.

**Requirements**

Anyone who uses Source Available Materials licensed under MGBSA 1.0 is allowed to use and modify the Licensed Code, Data, and Models solely for Permitted Purposes. But unlike the MGB Open Access License (MGBOA 1.0), users can only distribute the Licensed Materials if they are unchanged, without any modifications, and also only for Permitted Purposes. Each copy a user shares must:

• be accompanied by the MGBSA 1.0 license;
• keep all of MGB's notices, and any persistent identifier (such as a DOI) MGB provides;
• carry the attribution notices in plain text that search and repository-indexing tools can read, in a NOTICE file, README, model card, or repository metadata; and
• be shared under MGBSA 1.0 alone, with no additional terms.

These requirements keep the license attached to every copy, so a colleague who receives the Materials second-hand is still bound by it, and they let MGB find copies of its work on GitHub, Hugging Face, and other repositories.

Feedback. Users who improve the work cannot share their changes publicly, but they may send them to MGB. Anything a user chooses to send is licensed to MGB so it can be incorporated into a future release. The sender confirms they have the right to share it, that it contains no patient data unless properly de-identified, and, for a Model trained on patient data, that it has been assessed for memorization and re-identification risk. MGB may decline any submission. Sending feedback to MGB is not a prohibited distribution.

**Clinical Use**

Models released under MGBSA 1.0 have not been cleared, approved, or otherwise authorized by the FDA or any other regulator, and MGB makes no determination that any Model is suitable for clinical use. Clinical Use is not a Permitted Purpose. Any Clinical Use, including use in an IRB-approved human-subjects study, requires a separate written agreement with MGB. That agreement sets the study's protocol requirements, clinician review, safety reporting, insurance, and indemnity. This is deliberately stricter than MGBOA 1.0, which allows clinical research under an approved protocol without a separate agreement: for the Models MGB places in this tier, MGB should know about every study before a Model reaches a patient.

Every copy of a Model that is shared, and any Hosted Service MGB approves, must state that the Model is for non-commercial research use only and is not cleared for clinical use.

**Models**

• Derivative Models. Users may fine-tune, adapt, or otherwise modify a Model for their own internal research. They may not share a Derivative Model, an adapter, or a model distilled from a Model's Outputs, or make one available to others through a Hosted Service.

• Outputs. Outputs generated for Permitted Purposes may be published and shared, including in papers and research datasets. They may not be used to train or fine-tune a model meant to replicate the Model, except for the user's own internal research. Outputs generated through Clinical Use without an MGB agreement are not covered.

• Hosted Services. Running a Model, Derivative Model, or Data as a service for others counts as distribution and requires MGB's prior written approval. An approved service must show users the Model's name, an attribution to MGB, a link to the license, and a notice that it is for non-commercial research use only and not cleared for clinical use, and its users must be bound by terms that disclaim warranties and exclude liability on MGB's behalf.

• Research analysis. The license's ban on reverse engineering does not stop users from inspecting, evaluating, benchmarking, or auditing a Model's weights and parameters for research. The ban still protects anything MGB releases only in compiled, encrypted, or obfuscated form.

• Upstream Data Terms. Models are often trained on third-party datasets with their own use agreements. Users must follow any of those terms that apply to them; where they are stricter than MGBSA 1.0, they govern.

**Restrictions on Using the Licensed Code:**

1. No Commercial Use: MGBSA 1.0 is solely for Permitted Purposes, meaning non-commercial, non-revenue generating research.
   
2. No Forking: Licensees may only distribute the unmodified Data and Materials, and only for Permitted Purposes. They may not distribute modifications or Derivative Models, or make them available through a Hosted Service. Doing so immediately ends the Licensee's rights and exposes it to injunctive relief, damages, and attorney fees. An individual is personally liable only when acting on their own behalf; otherwise liability runs to the organization they act for.
 
3. No Clinical Use Without an MGB Agreement: Using a Model, Derivative Model, or Output in patient care, including in research, requires a separate written agreement with MGB.

   
4. No Training Data Extraction or Re-identification: Licensees may not try to extract or reconstruct a Model's training data, or re-identify anyone whose data was used to train it, except for security or privacy research that is promptly reported to MGB at OpenScience@mgb.org.

5. No Implied Rights to related software: Nothing in MGBSA 1.0 grants any third-party or software rights even if necessary to use or distribute the Data and Materials. Licensees are responsible for obtaining and maintaining their own licenses, at their own cost and expense, to any such third-party rights. MGBSA 1.0 grants no patent license, but MGB promises not to sue Licensees for patent infringement over permitted research use of the Materials as released.

6. No Implied Warranties or Representations: To the maximum extent the law permits, the Data and Materials are provided by MGB "as is," without any warranty that a Model or its Outputs are accurate, safe, or effective for clinical use. Deciding whether they are appropriate for an intended use rests with the Licensee, who assumes the risks of that use.

7. Limitation of Liability: To the maximum extent the law permits, MGB is not liable for any damages, direct or indirect, under any legal theory, including negligence, strict liability, and product liability, and including damages arising from Clinical Use. The limit, which appears in capital letters in the license so that it is conspicuous, also covers anyone claiming through the Licensee. It does not limit the Licensee's own liability to MGB.

8. Indemnification: A Licensee who uses the Materials outside Permitted Purposes (including Clinical Use without an MGB agreement), distributes modifications or Derivative Models, or runs a Hosted Service MGB has not approved must defend and indemnify MGB against resulting third-party claims, including claims by patients. Licensees who follow the license never owe this. It applies only to the extent the law governing the Licensee allows, so public institutions can accept the license.

9. Allocation of Responsibility: Each person or organization that uses, modifies, or distributes the Materials, including MGB, is responsible for its own acts, including any Clinical Use. MGB takes no responsibility for anyone else's use.

10. No Trademark or Name License: MGBSA 1.0 does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor (Mass General Brigham Incorporated in this case), or the names of its trustees, staff, or students, except as required for reasonable and customary use in describing the origin of the Data and Materials and reproducing the content of the NOTICE file.
 
11. Included Data; Personal Information: Although the Materials licensed under MGBSA 1.0 may include data, graphs, and/or Models, You may have obligations to comply with laws and policies concerning personal data or patient health information, and MGBSA 1.0 does not excuse those legal obligations.

12. Termination: Rights end immediately for commercial use, distributing modifications or Derivative Models, unapproved hosting, or Clinical Use without an MGB agreement. For any other breach, MGB gives written notice and the Licensee has 30 days to cure. Termination reaches only the Data, Materials, or Model the breach concerns. A Model may still be used for up to 90 days where needed to finish care already under way under an MGB agreement or to move patients and research participants safely to other care.

**Applying MGBSA 1.0**

• Consult first. Talk with your Innovation Licensing Manager before choosing MGBSA 1.0, and settle the license before the first public release. Changing terms afterward does not bind anyone who already received the work. Materials stay under the version of MGBSA they were released under unless MGB specifies otherwise.

• Gate every Model release. Use Hugging Face gated access, or an equivalent click-through, so users accept the license and identify themselves before downloading.

• Release notice. Place this notice in the release's LICENSE file and in its NOTICE file or model card:

Copyright [YEAR] Mass General Brigham Incorporated.

Licensed under the MGB Source Available License 1.0 (NC-ND).

Non-commercial research use only. No modified versions may be shared.

Not cleared for clinical use.

Persistent identifier: [DOI]

Commercial, clinical, and hosting requests: OpenScience@mgb.org

• Model card. State the Model's intended research use, validation status, and known limitations, with the statement that it is not cleared for clinical use. List every training dataset with its Upstream Data Terms, and say which datasets, if any, are released. Avoid describing the Model as safe or validated for patient care.

• Keep restricted data out. Before release, confirm the training-data rights for every Model, and keep patient data and data restricted by data use agreements out of the release.

• Monitor reuse. Register a DOI, publish checksums for released weights, and periodically search GitHub and Hugging Face for the project's attribution text, identifier, and checksums.
