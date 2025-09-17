Email coding must be at the _**end of the document**_ with a blank line above and below the coding

## DC Applicant OR Agent

![image](https://github.com/user-attachments/assets/8cb42388-4179-4248-87e3-fbfbc42cccee)

^XS,AGTNAME.DCAPPL;^RS,DCAGNTCON;^CS,DCCONTTYPE.DCAGNTCON,E,EMAIL;

^MA,RESET;

^MA,TO=^ND,CONTADD.DCAGNTCON;;^ES;^ES;

^MA,FROM=developmentcontrol@edgehill.gov.uk;

^MA,SUBJECT= Edgehill Borough Council - Planning Application ^ND,REFVAL.DCAPPL;;

^MA,BODY=Please find attached letter;

^MA,SENDMODE=AUTO;

^ES;


^CS,AGTNAME.DCAPPL;^RS,DCCONTACT;^CS,DCCONTTYPE.DCCONTACT,E,EMAIL;
^MA,RESET;
^MA,TO=^ND,CONTADD.DCCONTACT;;^ES;^ES;
^MA,FROM=developmentcontrol@edgehill.gov.uk;
^MA,SUBJECT= Edgehill Borough Council - Planning Application ^ND,REFVAL.DCAPPL;;
^MA,BODY=Please find attached letter;
^MA,SENDMODE=AUTO;
^ES; <br><br>


^CS,AGTNAME.DCAPPL;^RS,DCCONTACT;^CS,DCCONTTYPE.DCCONTACT,E,EMAIL;  <br>
^MA,RESET;  <br>
^MA,TO=^ND,CONTADD.DCCONTACT;;^ES;^ES;  <br>
^MA,FROM=developmentcontrol@edgehill.gov.uk;  <br>
^MA,SUBJECT= Edgehill Borough Council - Planning Application ^ND,REFVAL.DCAPPL;;  <br>
^MA,BODY=Please find attached letter;  <br>
^MA,SENDMODE=AUTO;  <br>
^ES; <br>

## DC Applicant AND Agent

[This statement is always going to send an email to the applicant, but the conditional statement states that there must be an applicant and an agent, then the agents email will be used. If there is an applicant and an agent and the agent does not have an email address, it will be sent to the applicant only.]

![image](https://github.com/user-attachments/assets/60f3d20e-1016-4081-8844-b9a99bde322f)


^XS,AGTNAME.DCAPPL;^XS,APPNAME.DCAPPL;^RS,DCAGNTCON;^CS,DCCONTTYPE.DCAGNTCON,E,EMAIL;^MA,TO=^ND,CONTADD.DCAGNTCON;;^ES;
^ES;^ES;^ES;^RS,DCCONTACT;^CS,DCCONTTYPE.DCCONTACT,E,EMAIL;^MA,TO=^ND,CONTADD.DCCONTACT;;^ES; ^ES;
^MA,FROM=developmentcontrol@AUTHORITYNAME.gov.uk; 
^MA,SUBJECT=AUTHORITY NAME - Planning Application - ^ND,REFVAL.DCAPPL;; 
^MA,BODY=Please see enclosed document for Planning Application ^ND,REFVAL.DCAPPL;
^MA,SENDMODE=AUTO; 
^MA,CONVERT=PDF; 


## DC Agent – Multiple Email Addresses

![image](https://github.com/user-attachments/assets/fc061492-3d02-4ff9-9105-589c7830529c)


^MA,RESET; 
^XS, DCCONCODE_AE.DCCONSULT;
^MA,TO=^ND,DCCONCODE_AE.DCCONSULT;;^ES; 
^XS,DCCONCODE_AC!EMAIL1.DCCONSULT;^MA,TO=^ND,DCCONCODE_AC!EMAIL1.DCCONSULT;;^ES; 
^XS,DCCONCODE_AC!EMAIL2.DCCONSULT;^MA,TO=^ND,DCCONCODE_AC!EMAIL2.DCCONSULT;;^ES; 
^MA,FROM=^ND,OFFCODE_E.DCAPPL;; 
^MA,SUBJECT=Consultation Letter for Application ^ND,REFVAL.DCAPPL;; 
^MA,BODY=Please see attached letter for your attention; 
^MA,SENDMODE=AUTO; 
^MA,CONVERT=PDF;

## DC Consultees

![image](https://github.com/user-attachments/assets/2d172486-e90b-40e2-8c90-f136d965f372)


^MA,TO=^ND,DCCONCODE_AE.DCCONSULT;; 
^MA,FROM=Planning@edgehill.gov.uk;; 
^MA,SUBJECT=Planning Application Consultation; 
^MA,BODY=Please find attached letter outlining a planning application(s) we want to consult you on.

For more information about planning at Edgehill District Council please see our website www.edgehill.gov.uk/planning;
^MA,CONVERT=PDF;
^MA,SENDMODE=AUTO;

## DC Parish [From Reception tab]

![image](https://github.com/user-attachments/assets/a1f016fc-e5cd-4477-8d67-2b72e0c002a2)


^RS,DCPARISH;^MA,TO=^ND,PARISH_PC!EMAIL.DCPARISH;;
^ES;
^MA,FROM=devcontrol@edgehill.gov.uk;
^MA,SUBJECT=Parish Consultation for ^ND,REFVAL.DCAPPL;;
^MA,BODY=Please read attached letter for ^ND,REFVAL.DCAPPL;
Site Address:

^IL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL; ^NL,ADDRESS.DCAPPL;

Kind Regards

Development Management
Edgehill District Council;

^MA,SENDMODE=AUTO;

## DC Ward [From Reception tab]

![image](https://github.com/user-attachments/assets/b9fa0e4b-bc25-4d8f-8c91-acbfb9dc92ce)


^MA,RESET;
^MA,TP=^RS,DCWARD;^RS,CNWARDCLLR;^XS,HISTORIC.CNWARDCLLR,E,T;
^RS,CNWCONTACT;^CS,CNCONTTYPE.CNWCONTACT,E,EMAIL;
^ND,CONTADD.CNWCONTACT;.^ES;^ES;^ES;^ES;
^MA,FROM=pssdsalesdemo@idoxgroup.com;
^MA,SUBJECT= Planning Consultation for Ward Councillor - ^ND,REFVAL.DCAPPL;
^MA,BODY= Planning Consultation

Application Reference: ^ND,REFVAL.DCAPPL;
Site Address: ^IL,ADDRESS.DCAPPL;
Proposal: ^ND,PROPOSAL.DCAPPL;

Please see attached pdf document for further details.

Regards  
Planning Team

;;
^MA,CONVERT=PDF;
^MA,SENDMODE=MANUAL;


## DC Neighbours/Contributors [Consideration>Contributors]

![image](https://github.com/user-attachments/assets/06b5f31f-045b-4274-88a5-a183173da610)

^MA,RESET;
^RS,DCNHBCONT;^CS,DCCONTTYPE.DCNHBCONT,E,EMAIL;
^MA,TO=^ND,CONTADD.DCNHBCONT;;^ES;^ES;
^MA,FROM=^ND,OFFCODE_E.DCAPPL; ;
^MA,SUBJECT=Representation Acknowledgment Letter from Edgehill Council;
^MA,BODY=Please see attached letter for Application for: ^ND,PROPOSAL.DCAPPL; ;
^MA,SENDMODE=AUTO;
^MA,CONVERT=PDF;

## AP Consultees

<img width="589" height="419" alt="image" src="https://github.com/user-attachments/assets/e3ecd1f3-399e-441a-8ccd-95c8098f77a9" />

^XS,APCONCODE_AE.APCONSULT;
^MA,RESET;
^MA,TO=^ND,APCONCODE_AE.APCONSULT;;
^MA,CC=;
^MA,FROM=planningappeal@edgehill.gov.uk;
^MA,SUBJECT=Planning Appeal Consultation;

^MA,BODY=Dear Consultee

Please find attached appeal notification regarding the above application.

Yours faithfully

Planning Appeals Team 
Edgehill Council;

^MA,SENDMODE=AUTO;
^MA,CONVERT=PDF;

^ES;




## AP Neighbours

![image](https://github.com/user-attachments/assets/38008e6d-2aef-4b49-82b3-4c748f25e280)


^RS,APNHBCONT;^CS,APCONTTYPE.APNHBCONT,E,EMAIL;
^MA,TO=^ND,CONTADD.APNHBCONT;;
^MA,BCC=planning.admin@edgehill.gov.uk;
^MA,FROM=devcontrol@edgehill.gov.uk;
^MA,SUBJECT= Edgehill DC Planning Appeal received - ^ND,REFVAL.APCASE;; 
^MA,BODY=Dear Sir / Madam
 
A Planning appeal at ^IL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; ^NL,ADDRESS.APCASE; has been received. 
 
Please read the attached letter.
 
Kind Regards
 
Development Management
Edgehill District Council;
 
^MA,SENDMODE=AUTO;
^ES;^ES;

## BC Agent [CC: applicant] or Applicant

![image](https://github.com/user-attachments/assets/83bc61ac-04e1-4345-8e58-bf73ecbbb1cb)
![image](https://github.com/user-attachments/assets/26b3cd66-59b2-4eab-a2c6-ed77156b9139)



^XS,AGTNAME.BCCASE;^RS,BCAGCONTACT;^CS,BCCONTYPE.BCAGCONTACT,E,EMAIL; 
^MA,TO=^RS,BCAGCONTACT;^CS,BCCONTYPE.BCAGCONTACT,E,EMAIL;^ND,CONTADD.BCAGCONTACT;;^ES;^ES;
^MA,CC=^RS,BCAPPCONTACT;^CS,BCCONTYPE.BCAPPCONTACT,E,EMAIL;^ND,CONTADD.BCAPPCONTACT;^ES;^ES;;
^MA,FROM=postal.addressing@edgehill.gov.uk;
^MA,SUBJECT=Building Control Application ^ND,REFVAL.BCCASE;;
^MA,BODY=Dear Applicant/Agent


Please see attached letter for your attention.


Regards

Postal Addressing Team;
^MA,SENDMODE=MANUAL;
^MA,CONVERT=PDF;
^ES;^ES;^ES;

^CS,AGTNAME.BCCASE;^RS,BCAPPCONTACT;^CS,BCCONTYPE.BCAPPCONTACT,E,EMAIL; 
^MA,TO=^RS,BCAPPCONTACT;^CS,BCCONTYPE.BCAPPCONTACT,E,EMAIL;^ND,CONTADD.BCAPPCONTACT;;^ES;^ES;
^MA,FROM=postal.addressing@edgehill.gov.uk;
^MA,SUBJECT=Building Control Application ^ND,REFVAL.BCCASE;;
^MA,BODY=Dear Applicant/Agent


Please see attached letter for your attention.


Regards

Postal Addressing Team;
^MA,SENDMODE=MANUAL;
^MA,CONVERT=PDF;
^ES;^ES;^ES;


## BC Applicant AND Agent

![image](https://github.com/user-attachments/assets/9625c739-61e9-49a0-8273-c5d1a9089cd4)


^XS,AGTNAME.BCCASE;^RS,BCAGCONTACT;^CS,BCCONTYPE.BCAGCONTACT,E,EMAIL;
^MA,RESET;
^MA,TO=^ND,CONTADD.BCAGCONTACT;^ES;^ES;;
^MA,CC=^RS,BCAPPCONTACT;^CS,BCCONTYPE.BCAPPCONTACT,E,EMAIL;^ND,CONTADD.BCAPPCONTACT;^ES;^ES;;
^MA,FROM=building.control@Edgehill.gov.uk;;
^MA,SUBJECT=Building Control Application - ^ND,REFVAL.BCCASE;;
^MA,BODY=
Dear ^XS,AGTNAME.BCCASE;^ND,AGTNAME.BCCASE;^ES;^CS,AGTNAME.BCCASE;^ND,APPNAME.BCCASE;^ES;

RE: ^IL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE;

Please see attached letter for your attention.


Regards

Edgehill Building Control;
^MA,SENDMODE=MANUAL;
^ES;
 ^CS,AGTNAME.BCCASE;^RS,BCAPPCONTACT;^CS,BCCONTYPE.BCAPPCONTACT,E,EMAIL;
^MA,RESET;
^MA,TO=^ND,CONTADD.BCAPPCONTACT;^ES;^ES;;
^MA,FROM=building.control@Edgehill.gov.uk;;
^MA,SUBJECT= Building Control Application - ^ND,REFVAL.BCCASE;;
^MA,BODY=
Dear ^XS,AGTNAME.BCCASE;^ND,AGTNAME.BCCASE;^ES;^CS,AGTNAME.BCCASE;^ND,APPNAME.BCCASE;^ES;
RE: ^IL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE; ^NL,ADDRESS.BCCASE;

Please see attached letter for your attention.


Regards

Edgehill Building Control;
^MA,SENDMODE=MANUAL;
^ES;

## BC Consultee

![image](https://github.com/user-attachments/assets/bee2e9a7-596e-4368-9fe3-c3953ae8c824)
![image](https://github.com/user-attachments/assets/2c8d3c7d-73e6-405d-ae92-0ecf7d1b0558)



^XS,AGTNAME.BCCASE;^RS,BCAGCONTACT;^CS,BCCONTYPE.BCAGCONTACT,E,EMAIL;
^MA,RESET;
^MA,TO=^ND,CONTADD. BCAGCONTACT;;^ES;^ES;
^MA,FROM=buildingcontrol@edgehill.gov.uk;
^MA,SUBJECT= Building Control Application;
^MA,BODY=Please find attached letter;
^MA,SENDMODE=AUTO;
^ES;


^CS,AGTNAME.BCCASE;^RS,BCAPCONTACT;^CS,BCCONTYPE.BCCONTACT,E,EMAIL;
^MA,RESET;
^MA,TO=^ND,CONTADD.BCCONTACT;;^ES;^ES;
^MA,FROM= buildingcontrol@edgehill.gov.uk;
^MA,SUBJECT=Building Control Application;
^MA,BODY=Please find attached letter;
^MA,SENDMODE=AUTO;
^ES;

## Licensing Agent or Applicant 

![image](https://github.com/user-attachments/assets/108c29ce-be56-48d3-b242-65f4f53a38ae)
![image](https://github.com/user-attachments/assets/011f0bbb-011d-4620-bcc8-4d1d9d5e98fd)


^XS,FULLNAME.LIAGENT;^RS,LIAGTCONT;^CS,LICONTTYPE.LIAGTCONT,E,EMAIL;^XS,CONTADD.LIAGTCONT;
^MA,RESET;
^MA,TO=^ND,CONTADD.LIAGTCONT;;
^MA,BCC=ijames@hotmail.com;
^MA,FROM=licensing@edgehill.gov.uk;
^MA,SUBJECT=Important Information Regarding ^ND,LICNTYPE_D.LICASE; - ^ND,REFVAL.LICASE;;
^MA,BODY=Please find attached a document for your attention regarding your ^ND,LICNTYPE_D.LICASE; - ^ND,REFVAL.LICASE;

Premises:
^ND,CPTRADEAS.LICASE; ^IL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE;

All future communications to yourselves will be by email. Please inform us of any changes to your email address.

Regards

Edgehill Licensing Department;

^MA,SENDMODE=AUTO;
^ES;^ES;^ES;^ES;

^CS,FULLNAME.LIAGENT;^RS,LIAPPCONT;^CS,LICONTTYPE.LIAPPCONT,E,EMAIL;^XS,CONTADD.LIAPPCONT;
^MA,RESET;
^MA,TO=^ND,CONTADD.LIAPPCONT;;
^MA,BCC=ijames@hotmail.com;
^MA,FROM=licensing@edgehill..gov.uk;
^MA,SUBJECT=Important Information Regarding ^ND,LICNTYPE_D.LICASE; - ^ND,REFVAL.LICASE;;
^MA,BODY=Please find attached a document for your attention regarding your ^ND,LICNTYPE_D.LICASE; - ^ND,REFVAL.LICASE;

Premises:
^ND,CPTRADEAS.LICASE; ^IL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE; ^NL,ADDRESS.LICASE;

All future communications to yourselves will be by email. Please inform us of any changes to your email address.

Regards

Edgehill Licensing Department;

^MA,SENDMODE=AUTO;
^ES;^ES;^ES;^ES;




## Licensing Consultee Email Command

![image](https://github.com/user-attachments/assets/a0826e53-5f14-48ed-9a14-d5c9af18b6ac)


^MA,RESET;
^MA,TO=^ND,LICONCODE_AE.LICONSULT;;
^MA,FROM=licensing_team@edgehill.gov.uk;
^MA,SUBJECT=New Premises Licence Application Received;
^MA,BODY=Please see attached regarding a new licence application/notification

All future communications to yourselves will be by email. Please inform us of any changes to your email address.

Regards

Local Authority Licensing Department.;

^MA,SENDMODE=AUTO;


## SRCUSTOMER – Email Complainant 

![image](https://github.com/user-attachments/assets/e5704c99-f95b-4444-bfda-7a8970df2969)


^MA,RESET;
^RS,SRCONTACT;^CS,SRCONTTYPE.SRCONTACT,E,EMAIL;
^MA,TO=^ND,CONTADDR.SRCONTACT; ;
^MA,FROM=safety@edgehill.gov.uk;
^MA,SUBJECT=^ND,REFVAL.SRREC;;
^MA,BODY= Regarding ^ND,REFVAL.SRREC;, please see the attached document;
^MA,SENDMODE=AUTO;
^ES;^ES;

## EN Complainant

![image](https://github.com/user-attachments/assets/32c5440d-7ec9-4354-a43b-e40e548225cb)


^MA,RESET;
^RS,ENCMPLCONT;^CS,ENCONTYPE.ENCMPLCONT,E,EMAIL;
^MA,TO=^ND,CONTADD.ENCMPLCONT;;
^MA,FROM=devcontrol@edgehill.gov.uk;
^MA,BCC=planenforcement@edgehill.gov.uk;
^MA,SUBJECT= Edgehill DC Planning Enforcement - ^ND,REFVAL.ENCASE;;

^MA,BODY=Dear complainant, 

Following receipt of your enquiry, please read the attached correspondence for ^ND,REFVAL.ENCASE; at 

^IL,ADDRESS.ENCASE; ^NL,ADDRESS.ENCASE; ^NL,ADDRESS.ENCASE; ^NL,ADDRESS.ENCASE; ^NL,ADDRESS.ENCASE; ^NL,ADDRESS.ENCASE; ^NL,ADDRESS.ENCASE;

Kind Regards

Development Management
Edgehill District Council;

^MA,SENDMODE=MANUAL;
^ES;^ES;


