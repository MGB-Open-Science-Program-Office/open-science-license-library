# MGB Open Source License 1.0 Best Practice Guide

The MGB Open Source License 1.0 (MGB 1.0) is a permissive license that was drafted to enable Open Source projects within the highly regulated clinical-research space, such as within Mass General Brigham and other Academic Medical Centers (AMCs). MGB 1.x is built on Apache 2.0, and it is designed for what AMCs increasingly release: not only code, but trained models, model weights, and research datasets. While the most popular permissive licenses (MIT and Apache 2.0) are quite similar to MGB 1.0, there are a number of key differences, most of which address clinical risk and help AMCs find their own work once it has been released.

# Use Cases

**For Researchers**

The National Institutes of Health (NIH), as well as many other entities providing research grants to Academic Medical Centers and their researchers, promote the broad dissemination of research products, including grant-funded and/or developed research software, models, and data. Openly sharing research software, as well as source and object code, provides transparency and serves the key objectives of rigor and reproducibility as part of the responsible conduct of research. These objectives are consistent with existing NIH data sharing policies and guidance. Making software and models “open” means sharing them in a way that allows researchers to use, modify, and redistribute them. This can be done by releasing them in an open-source format in an appropriate, unrestricted, publicly accessible repository with version control, such as GitHub or Hugging Face.
MGB 1.0 goes a step further toward FAIR (Findable, Accessible, Interoperable, Reusable) research outputs. Every copy and derivative of an MGB 1.x release must carry its attribution notices in searchable text, along with any persistent identifier (such as a DOI) that MGB provides. That means your work, and the work built on it, stays findable. MGB 1.0 also disclaims liability for problems associated with the software after it is released, and states plainly that the work has not been cleared by the FDA or any other regulator for clinical use.

**For Developers**

Like MIT and Apache, MGB 1.0 is easy to add to your code, letting you get your open source software out into the academic community immediately. Anyone can download and run the code or model without agreeing to anything. Plus, for-profit companies and individuals are able to use your code in their commercial applications without licensing disruption, meaning you are able to get your project into the hands of large software companies, a common entry point into future commercial relationships. Another major incentive is the clear clinical-research risk terms, which give developers working within AMCs alignment with AMC policies and restrictions. The well-defined terms of the license lay out exactly what one can and can’t do with the software, fostering confidence and clarity for users.

# For AI Model Releases

Most open source licenses were written for code. MGB 1.0 is written for code, model materials, and data together. Model architecture, parameters, weights, and related artifacts are expressly covered. Fine-tuned, quantized, pruned, and merged versions of an MGB model are Derivative Works and carry MGB’s notices. Adapters (such as LoRA adapters) published separately must name the MGB model as their base model, so they appear in the model’s Hugging Face model tree. Training data is part of a release only if MGB expressly includes it. Unreleased training data, including patient data and third-party data held under a data use agreement, is never licensed. Outputs of a model are free to use.

# Grant Overview

Open source licenses come in two varieties: Permissive and Copyleft. MGB 1.0 is in the permissive category, meaning that users can do (nearly) anything they want with the code, with a few articulated exceptions. The license splits the licensed intellectual property into two groups of rights: Patent rights and Non-Patent rights.

Non-Patent rights. The non-patent grant covers copyright, trade secret, and database rights. This matters for AI releases, because model weights and datasets may fall outside copyright. The trade secret grant reaches only what is actually released, as a promise that no contributor will assert trade secret rights against it. It grants nothing in unpublished know-how. Database rights include the sui generis rights recognized in the EU and UK, which matter when a dataset includes contributions from collaborators there.

Patent rights. Open source development must grant licensees freedom to use and distribute the software, which requires addressing patents alongside copyrights to truly enable unrestricted collaboration. This practice also discourages patent “trolls,” or aggressive litigation, assuring both the author and downstream users that they won’t be sued for using the software. In an attempt to balance Mass General Brigham’s protective interest in its extensive patent portfolio with the proper downstream enablement of open source software, MGB 1.0 expressly limits licensed patents to contributor inventions that have elements (or “claims”) that overlap with (read: are embodied by) those of the licensed code. This is a more narrowly tailored patent grant than the broader Apache 2.0 grant to “infringing” patent claims. As with Apache 2.0, anyone who sues claiming the work infringes a patent loses their patent license.

Acceptance. No one has to accept MGB 1.0 to download or run the code or a model, or to use its outputs. Anyone who copies, modifies, or distributes the work, or its model materials and data, accepts the license as a binding contract, whether or not those materials are protected by copyright. This keeps the license’s protections attached to model weights, which may not be copyrightable. In practice, any hospital or company that downloads a model into its own environment has made a copy, and so has accepted the license.

# Redistribution Requirements

Anyone who redistributes code, models, or data licensed under MGB 1.0 must include the following with their copy:

1.	A copy of the license itself
  
3.	Prominent notices on any modified files stating that they were changed

4. All original copyright, patent, trademark, and attribution notices, including any persistent identifier or permanent link that MGB provides (such as a DOI). This applies to every distribution, including model weights shared on their own.
  
5.	The contents of the NOTICE file, in plain text that search and repository-indexing tools can read, in a NOTICE file, README, model card, or repository metadata
  
6.	If the work is redistributed under the redistributor’s own terms, or offered as a hosted service, terms that disclaim warranties and exclude liability on behalf of all contributors, and that carry MGB 1.0’s patient data and clinical use notices
  
7.	If an adapter is distributed on its own, a statement naming the MGB work as its base model (on Hugging Face, in the base-model metadata), the clinical use notice, and a statement that the adapter changes the model’s behavior.
  
Requirements 3 and 4 are a major differentiator between MGB 1.0 and other permissive licenses, which do not require searchable, repository-indexed inclusion of author acknowledgment. Today, AMC code and models are widely reposted on GitHub, Hugging Face, and other repositories without findable attribution, so AMCs often cannot locate their own work. Under MGB 1.x, MGB and other owners can search for their attribution strings and identifiers and find compliant copies and derivatives. Requirement 5 keeps MGB’s protections in place when a vendor builds MGB’s work into its own product or service, so a hospital using that product is bound to MGB’s disclaimer through the vendor contract it signs.

Also of note is that the original code to which the licensee adds improvements is still covered by the MGB 1.x license, hence the need to make sure that a copy of the license follows along with any derivative works. This also connects to the obligation to identify the changes licensees have made to the original version. This differentiation is needed, not only to understand which elements are covered by the original MGB 1.x license, but also to help future users identify improvements made by downstream licensees, who retain full ownership and IP rights over their creations. Note: These licensees (and the original author) are free to distribute additions in whichever way they desire, commercially or otherwise.

# Use Summary
MGB 1.0 explicitly describes what users are allowed to do with the licensed code and models. Under this license, users can:

1.	Run the code or model: No agreement is needed to download or run the work, and outputs are free to use.
  
2.	Use the code commercially: Anyone can include the licensed code or model in proprietary software that they then sell to customers.

3.	Alter the code or model: Developers are permitted to modify the original code and to fine-tune, quantize, adapt, or merge the model.

4. Distribute any copies or modifications: An individual or organization is allowed to copy and/or update the work, then make that version available to others (even commercially), subject to the Redistribution Requirements above.

5.	Sublicense or offer as a service: A company can distribute its reworked version under its own terms, or offer it as a hosted service, as long as those terms carry MGB 1.x’s disclaimer, liability limit, and notices.
  
7.	Place warranty: While redistributing the code or model, an individual or organization may choose to offer, and charge a fee for, support, warranty, indemnity, or other liability obligations. It does so only on its own behalf, and it must indemnify MGB and other contributors for any resulting liability.

# Risk Management Summary
1.	No Implied Rights to related software:  Nothing in MGB 1.0  grants any third party or software even if necessary to use or distribute the Work licensed under this License. Licensees are responsible for obtaining and maintaining their own licenses, at its own cost and expense, to any such third-party rights.
  
2.	No Implied Warranties, No Representations, and No Liability for Any Damages: The Work licensed under MGB 1.0 is provided by licensor and contributors “as is”.

  
3.	No Trademark or Name License:  MGB 1.0 does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor (Mass General Brigham Incorporated in this case), except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of the NOTICE file.

  
4.	Included Data; Personal Information. Although the Work licensed MGB 1.0 may include data, graphs, and / or model materials, You may have obligations to comply with laws and policies concerning personal data or patient health information, and MGB 1.0 does not excuse those legal obligations. 

# MGB OS License 1.0 vs other Permissive Licenses

**MGB OS License 1.0 vs. the MIT License**
• MGB 1.0 requires notices on changed files, and searchable, persistent attribution that follows copies, model weights, and adapters.

• MGB 1.0 includes an e0press patent grant, which ends for anyone who brings a patent suit over the work. MIT has no patent terms.

• MGB 1.0 includes e0press risk management around clinical use, personal information, third-party rights, trademark and name rights, allocation of responsibility, and re-release of the code under a different license and warranty.

• MGB 1.0 e0pressly covers model weights, data, and database rights. MIT addresses only “the Software.”

• In MIT there is ambiguity about whether non-e0plicit terms e0ist; there is none when it comes to MGB 1.0. The language of the license makes the protection of the Licensor and AMC IP clear.


**MGB OS License 1.0 vs. the Apache 2.0 License**

 <img width="888" height="467" alt="image" src="https://github.com/user-attachments/assets/5d51dbe4-b69b-4e31-a38b-2e8a2be97bfe" />

**Beyond a narrower patent grant, MGB 1.0 differs from Apache 2.0 in these ways:**  

• Model materials and data: MGB 1.0 defines Model Materials, sets out which training data is and is not licensed, and states what its trade secret and database grants cover.
• Derivative Works: Apache 2.0’s “original work of authorship” test may not reach fine-tuned weights or derived datasets. MGB 1.0 covers modified weights and derived datasets, and e0cludes outputs.

• Acceptance: Apache 2.0 is a license only. MGB 1.0 forms a contract with anyone who copies, modifies, or distributes the work, so its terms reach model weights that may not be copyrightable, while running the work requires no agreement.

• Attribution and traceability: MGB 1.0 adds searchable notices, persistent identifiers, and base-model statements for adapters.

• Pass-through: Anyone redistributing under their own terms, or offering the work as a service, must carry MGB 1.0’s disclaimer, liability limit, and notices to their customers.

• Clinical risk: MGB 1.0 adds the clinical use and regulatory notice, a clinical use disclaimer, and a conspicuous liability limit that covers product liability and clinical use.

• Termination: Apache 2.0 ends rights only for patent litigation. MGB 1.0 also ends rights, after notice and a chance to cure, for the part of the work a licensee fails to comply with.

**MGB OS License 1.0 vs. the BSD License**

Beyond MGB 1.0’s e0plicit risk mitigation language as previously described, it features clear definitions of critical terms (“Work,” “Contributor,” “Licensor,” “Model Materials,” “Derivative Works,” “Clinical Use,” etc.), unlike the BSD license, removing ambiguity.

**Release Best Practices**

The license works best when the release itself is prepared with care. Before releasing under MGB 1.0:

1.	Add the license and a NOTICE file: Include the full license te0t and a NOTICE file that names Mass General Brigham, the project, and its persistent identifier.
  
2.	Obtain a persistent identifier: Register a DOI (for e0ample, through Zenodo) or a Software Heritage identifier, and include it in the NOTICE file.

3.	Write a model card: Describe the intended research use, validation status, and known limitations, and include the clinical use notice. Avoid describing the work as safe or validated for clinical use; statements like that can undercut the license’s disclaimer.

4. Complete repository metadata: On Hugging Face, set the license tag and model card metadata, and publish checksums for released weights so e0act copies can be identified.

5. Document training data: List the datasets used and say which, if any, are released. Keep patient data and data restricted by data use agreements out of the release.

6. Plan for clinical deployment: If hospitals or companies are likely to want a validated version for patient care, contact OSTL about a signed clinical deployment agreement. Where open release is not appropriate, consider the MGB Open Access License (NC).

7. Monitor reuse: Periodically search GitHub and Hugging Face for the project’s attribution string, identifier, and checksums.
