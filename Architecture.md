Dynaswap’s proposed security architecture for accessing and handling sensitive data will be described in this section. Many security, data processing, and data transfer features were employed to ensure data protection and support collaborative and dynamic scientific research and training. An overview of the proposed architecture is shown in Figure 1. Each of the concepts introduced in this figure will be described in detail below with references provided for further information. 


### Login Control
The first step in a user attempting to gain access to the Dynaswap security architecture is for that user to log in and be authenticated by the system. When a user is authenticated by the system his or her identity is confirmed and the user can be granted access to the appropriate data. Dynaswap’s proposed method of confirming a user’s identity is a password-less Authentication-Authorization scheme (AuthN-AuthZ) based on a novel Bio-Capsule authentication model. 

**Bio-Capsule Authentication Model.** This authentication model is based on the generation of a Bio-Capsule (BC). The BC is made through key extraction from a Reference Subject (RS - a random physical object or image) and the user’s biometric data. The key is then transformed and user and RS attributes are fused to generate the Bio-Capsule. The process is shown in Figure 2. This user-friendly method of authentication allows the user to use face identification to log in and meet rigorous security standards. For BC based authentication, the user’s biometrics will be saved with the initial login and used for all future authentications. 
For more information on Bio-Capsule Authentication, see the references below: 

* Yan Sui, Xukai Zou, Eliza Y. Du, and Feng Li. Design and analysis of a highly user-friendly, secure, privacy-preserving, and revocable authentication method. IEEE Transactions on Computers, 63(4):902–916, 2014.
* Yan Sui, Xukai Zou, and Eliza Yingzi Du. Biometrics-based authentication: A new approach. In Computer Communications and Networks (ICCCN), 2011 Proceedings of 20th International Conference on, pages 1–6. IEEE, 2011.

**Authentication-Authorization Protocol.** Authentication verifies a user’s identity and authorization gives that user access to specific accounts. The Bio-capsule model will lend some unique advantages to Dynaswap’s Authentication-Authorization (AuthN-AuthZ) protocol. One advantage of the new BC model is that the RS (Reference Subject) can be shared by all users but each user will receive a unique BC from his/her biometrics. Also, for two RSs, a user will get two totally different BCs using the same biometrics. This unique property enables us to combine authentication and authorization together into one step. For each role group, an RS is associated. The user will register using his/her biometrics and the RS corresponding to the role to which the user has been assigned. During login, the user first selects his/her role, and then his/her biometrics is captured.The login client gets the RS corresponding to the role from the server, computes the user’s BC, and send the BC to the server for authentication. Upon successful authentication, the user is not only authenticated but also authorized to perform the allowed operations and/or access the data associated with the role.

### Access Control
Once a user is authenticated by the system and authorized to log in to a certain role, there must be controls in place to determine what data the user can access based on the particular role that user is authorized to perform in the system. Access to data within Dynaswap will be defined by cryptography-based hierarchical access control (CHAC) and the system will be enhanced by Duel Level Key Management Scheme (DLKM) which will enable system administrators to dynamically change roles in the hierarchical model to suit their needs.  

**Cryptography-Based Hierarchical Access Control (CHAC).** Both roles and scientific data can be organized in a hierarchical manner within the cryptography-based hierarchical access control scheme. If a user U with role R can access data D, U is automatically able to access all the data that are the children or descendants of D and in addition, to access all the data associated with the children or descendants of R. CHAC is used in this project to enable this kind of extended and fine-tuned access control. The idea is as follows: For each node n in the data hierarchy, there is a key K associated with n. The data D of the node n is encrypted using key K. A user, in order to access D, must have the corresponding key K to decrypt the encrypted D. Moreover, for K, any children c’s key Kc can be computed from K. Thus, U can decrypt and access data Dc which is a child of D and encrypted by Kc. For an example of the structure of this system, see Figure 3. 

For more information on CHAC, see the paper cited below.

* Selim G. Akl and Peter D. Taylor. Cryptographic solution to a problem of access control in a hierarchy. ACM Transactions on Computer Systems (TOCS), 1(3):239–248, 1983.
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.518.7485&rep=rep1&type=pdf 

**Duel-Level Key Management Scheme (DLKM).** Key management is the system the project uses to grant users access to certain data, according to the user’s role. As was shown in the CHAC section, the key is what gives a user access to its own data and the data of all of its child roles. Dynaswap uses a DLKM scheme, which combines Atallah’s key management scheme for dynamic hierarchy with an Access Control Polynomial based uniform key management scheme. The strength of this system is its ability to dynamically change both the relationships between  roles and users assigned to certain roles in the system. Also, the keys in the hierarchy have the property that any high-level key can derive its low-level keys but the reverse is not allowed. This will ensure the security of any information that can be accessed by the roles in this hierarchy. 

For more information on Atallah’s Scheme and Access Control Polynomial, see the papers cited below.

* Mikhail J. Atallah, Marina Blanton, Nelly Fazio, and Keith B. Frikken. Dynamic and efficient key management for access hierarchies. ACM Transactions on Information and System Security (TISSEC), 12(3):18, 2009.

* Xukai Zou, Y.-S. Dai, and Elisa Bertino. A practical and flexible key management mechanism for trusted collaborative computing. In INFOCOM 2008. The 27th Conference on Computer Communications.IEEE, pages 538–546. IEEE, 2008.

### Data Access
Once a user is authenticated and authorized to access a certain role, he or she should be able to view the appropriate data stored on the life sciences research server. Currently, the Dynaswap project works with the OpenMRS database, an open source electronic medical records system. However, the Dynaswap security architecture could be applied to other databases where sensitive health information is stored. 

**OpenMRS.** OpenMRS is an open source electronic medical records system which was developed in 2004 to help improve information management in clinics which operate in developing countries. Dynaswap runs on an OpenMRS image (virtual machine) and allows users to securely access information stored in an OpenMRS database. The roles and relationships in OpenMRS’s heirachical role model can also be changed using Dynaswap’s DLKM schema. 

For more information on OpenMRS, see the link below.
* https://openmrs.org/about/ 


### Computation
Once the data is accessed researchers using this system will want to use a variety of computational methods to analyze and process the data. The challenge of securing the computational processes which researchers may use is that the data may have varying levels of sensitivity, which means that varying levels of security must be applied to the processes. To protect the data, Secure Data Provenance (SDP) techniques are used, which aim to secure the data through its entire lifecycle. Dynaswap secures computational workflows with SDP and advanced secure multi-party computation (SMPC). 

**Secure Data Provenance (SDP).** Data provenance (i.e., the metadata of data) records the what, who/which, when, where, and how about the data when the data has been changed from one state (value) to the next. The integrity of data provenance is critical and is secured with SDP. Specifically, this project will use cryptographic hash function and/or MAC on data and its provenance to guarantee their integrity, use hash chain to guarantee the integrity and traceability of the history of the data, use a signature-based mutual agreement method for the entities involved in the computational workflow to guarantee consensus and linkability and to prevent repudiation, and, if needed, use encryption on data and/or its provenance for their confidentiality and privacy.

For more information on SDP, see the paper cited below.

* Mohammed Rangwala, Zhengli Liang, Wei Peng, Xukai Zou, and Feng Li. A Mutual Agreement Signature Scheme for Secure Data Provenance. environments, 13:14.

**Secure Multi-Party Computation (SMPC).** SMPC sheds light on privacy-preserving computation in scientific infrastructures. When accessing highly sensitive data additional security functions need to be enforced. Dynaswap identifies the sensitivities of scientific data, analyzes its access/computation requirements, designs optimized SMPC protocols, and implements privacy-preserving computations for computational workflows.

For information on SMPC-based privacy-preserving computation protocols, see the papers cited below. 

* Tamara Dugan and Xukai Zou. A Survey of Secure Multiparty Computation Protocols for Privacy Preserving Genetic Tests. In Connected Health: Applications, Systems and Engineering Technologies (CHASE), 2016 IEEE First International Conference on, pages 173–182. IEEE, 2016.

* Tamara Dugan and Xukai Zou. Privacy-preserving evaluation techniques and their application in genetic tests. In Smart Health, volume 1, pages 2–17. Elsevier, 2017
