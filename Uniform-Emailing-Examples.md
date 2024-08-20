## DC Applicant OR Agent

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
^ES;

## DC Applicant AND Agent

[This statement is always going to send an email to the applicant, but the conditional statement states that there must be an applicant and an agent, then the agents email will be used. If there is an applicant and an agent and the agent does not have an email address, it will be sent to the applicant only.]

^XS,AGTNAME.DCAPPL;^XS,APPNAME.DCAPPL;^RS,DCAGNTCON;^CS,DCCONTTYPE.DCAGNTCON,E,EMAIL;^MA,TO=^ND,CONTADD.DCAGNTCON;;^ES;
^ES;^ES;^ES;^RS,DCCONTACT;^CS,DCCONTTYPE.DCCONTACT,E,EMAIL;^MA,TO=^ND,CONTADD.DCCONTACT;;^ES; ^ES;
^MA,FROM=developmentcontrol@AUTHORITYNAME.gov.uk; 
^MA,SUBJECT=AUTHORITY NAME - Planning Application - ^ND,REFVAL.DCAPPL;; 
^MA,BODY=Please see enclosed document for Planning Application ^ND,REFVAL.DCAPPL;
^MA,SENDMODE=AUTO; 
^MA,CONVERT=PDF; 


## DC Agent – Multiple Email Addresses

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

^MA,TO=^ND,DCCONCODE_AE.DCCONSULT;; 
^MA,FROM=Planning@edgehill.gov.uk;; 
^MA,SUBJECT=Planning Application Consultation; 
^MA,BODY=Please find attached letter outlining a planning application(s) we want to consult you on.

For more information about planning at Edgehill District Council please see our website www.edgehill.gov.uk/planning;
^MA,CONVERT=PDF;
^MA,SENDMODE=AUTO;

## DC Parish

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

## AP Neighbours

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

## BC Applicant AND Agent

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

