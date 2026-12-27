

# AWS Regions for your projects

**Note**  
Our new AWS experience lets you build using AWS accounts created with preconfigured defaults. If you have regulated workloads, want complete control over where your content is stored, or require advanced features right away, such as networking and security services, [sign up for AWS (advanced)](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html). [Compare sign-up options](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html#compare-sign-up-options).

When you create your project, AWS assigns it to one of the following Regions based on the country in your contact address: US East (Ohio) (`us-east-2`), Europe (Ireland) (`eu-west-1`), Europe (London) (`eu-west-2`), Europe (Stockholm) (`eu-north-1`), Asia Pacific (Mumbai) (`ap-south-1`), Asia Pacific (Tokyo) (`ap-northeast-1`), or Asia Pacific (Sydney) (`ap-southeast-2`). The tables on this page list the countries assigned to each Region.

The following are considerations for the selected AWS Region for your account:
+ If you change your contact information in AWS Settings, your selected Region will not change. If you need to access a specific Region, use Sign up for AWS (advanced). You can also activate advanced features for your account to select different Regions.
+ AWS may introduce additional supported Regions, but those will only be available for new sign-ups. To see the latest supported Regions, see the tables below. If you already have a project, you can find your selected Region in [AWS Settings](#project-regions-find).
+ Global services are available with your project. These services are accessed via a single region that may differ from your home region. For more information, see [AWS Fault Isolation Boundaries](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/global-services.html). In addition, there are some services which are available in specific Regions. In the AWS Management Console, you can view these services in certain Regions, but you'll return to your selected Region when you navigate to a different service.
+ If you use Amazon Bedrock, you can use APIs that do not create resources in all commercial AWS Regions that are enabled by default.
+ If you use CloudFront, certain features that would create resources outside of your selected Region aren't available. This includes using AWS WAF with CloudFront.
+ Some CloudTrail events involving the global services are recorded in the Region where the global service operates. You have access to these events.
+ AWS WAF and Amazon CloudWatch Logs are available in US East (N. Virginia) (`us-east-1`).

You can find what is the selected Region for all projects in your account by using AWS Settings. In the AWS Management Console, most service consoles are hosted in the Region you are in, including Bedrock and SageMaker. If you ever look at a service console from a global service, the console automatically routes all your API calls to the appropriate Region for the global service.

## Find the selected AWS Region for your projects
<a name="project-regions-find"></a>

As a best practice, we recommend that you always confirm the AWS Region for your project before you create any AWS resources.

**To find the selected AWS Region for your projects**

1. Open AWS Settings at [https://settings.aws.com](https://settings.aws.com).

1. In the main navigation pane, choose **Project**.

1. In the **Overview** section, choose **Additional Info**.

   In this view, you can also find the AWS account ID associated with your project.

1. For **Region**, you'll see the AWS Region your project has been provisioned in.

When you create Regional AWS resources in any of your projects, the Amazon Resource Names of these resources will include this AWS Region.

## Countries where Regional resources are provisioned in US East (Ohio) (`us-east-2`)
<a name="project-regions-amer"></a>


| Country name | Country code | 
| --- | --- | 
| Anguilla | AI | 
| Antigua and Barbuda | AG | 
| Argentina | AR | 
| Aruba | AW | 
| Bahamas | BS | 
| Barbados | BB | 
| Belize | BZ | 
| Bermuda | BM | 
| Bolivia | BO | 
| Bonaire, Sint Eustatius and Saba | BQ | 
| Brazil | BR | 
| British Virgin Islands | VG | 
| Canada | CA | 
| Cayman Islands | KY | 
| Chile | CL | 
| Colombia | CO | 
| Costa Rica | CR | 
| Curaçao | CW | 
| Dominica | DM | 
| Dominican Republic | DO | 
| Ecuador | EC | 
| El Salvador | SV | 
| Falkland Islands | FK | 
| French Guiana | GF | 
| Grenada | GD | 
| Guadeloupe | GP | 
| Guatemala | GT | 
| Guyana | GY | 
| Haiti | HT | 
| Honduras | HN | 
| Jamaica | JM | 
| Martinique | MQ | 
| Mexico | MX | 
| Montserrat | MS | 
| Nicaragua | NI | 
| Panama | PA | 
| Paraguay | PY | 
| Peru | PE | 
| Puerto Rico | PR | 
| Saint Barthélemy | BL | 
| Saint Kitts and Nevis | KN | 
| Saint Lucia | LC | 
| Saint Martin | MF | 
| Saint Pierre and Miquelon | PM | 
| Saint Vincent and the Grenadines | VC | 
| Sint Maarten | SX | 
| Suriname | SR | 
| Trinidad and Tobago | TT | 
| Turks and Caicos Islands | TC | 
| U.S. Virgin Islands | VI | 
| United States | US | 
| Uruguay | UY | 
| Venezuela | VE | 

## Countries where Regional resources are provisioned in Europe (Ireland) (`eu-west-1`)
<a name="project-regions-eu-west-1"></a>


| Country name | Country code | 
| --- | --- | 
| Faroe Islands | FO | 
| Iceland | IS | 
| Ireland | IE | 
| Isle of Man | IM | 

## Countries where Regional resources are provisioned in Europe (London) (`eu-west-2`)
<a name="project-regions-eu-west-2"></a>


| Country name | Country code | 
| --- | --- | 
| Guernsey | GG | 
| Jersey | JE | 
| United Kingdom | GB | 

## Countries where Regional resources are provisioned in Europe (Stockholm) (`eu-north-1`)
<a name="project-regions-emea"></a>


| Country name | Country code | 
| --- | --- | 
| Åland Islands | AX | 
| Albania | AL | 
| Algeria | DZ | 
| Andorra | AD | 
| Angola | AO | 
| Antarctica | AQ | 
| Armenia | AM | 
| Austria | AT | 
| Azerbaijan | AZ | 
| Bahrain | BH | 
| Belarus | BY | 
| Belgium | BE | 
| Benin | BJ | 
| Bosnia and Herzegovina | BA | 
| Botswana | BW | 
| Bouvet Island | BV | 
| Bulgaria | BG | 
| Burkina Faso | BF | 
| Burundi | BI | 
| Cabo Verde | CV | 
| Cameroon | CM | 
| Central African Republic | CF | 
| Chad | TD | 
| Comoros | KM | 
| Congo (Brazzaville) | CG | 
| Congo (DRC) | CD | 
| Côte d'Ivoire | CI | 
| Croatia | HR | 
| Cyprus | CY | 
| Czech Republic | CZ | 
| Denmark | DK | 
| Djibouti | DJ | 
| Egypt | EG | 
| Equatorial Guinea | GQ | 
| Eritrea | ER | 
| Estonia | EE | 
| Eswatini | SZ | 
| Ethiopia | ET | 
| Finland | FI | 
| France | FR | 
| French Southern Territories | TF | 
| Gabon | GA | 
| Gambia | GM | 
| Georgia | GE | 
| Germany | DE | 
| Ghana | GH | 
| Gibraltar | GI | 
| Greece | GR | 
| Greenland | GL | 
| Guinea | GN | 
| Guinea-Bissau | GW | 
| Hungary | HU | 
| Iraq | IQ | 
| Israel | IL | 
| Italy | IT | 
| Jordan | JO | 
| Kenya | KE | 
| Kosovo | XK | 
| Kuwait | KW | 
| Latvia | LV | 
| Lebanon | LB | 
| Lesotho | LS | 
| Liberia | LR | 
| Libya | LY | 
| Liechtenstein | LI | 
| Lithuania | LT | 
| Luxembourg | LU | 
| Madagascar | MG | 
| Malawi | MW | 
| Mali | ML | 
| Malta | MT | 
| Mauritania | MR | 
| Mauritius | MU | 
| Mayotte | YT | 
| Moldova | MD | 
| Monaco | MC | 
| Montenegro | ME | 
| Morocco | MA | 
| Mozambique | MZ | 
| Namibia | NA | 
| Netherlands | NL | 
| Niger | NE | 
| Nigeria | NG | 
| North Macedonia | MK | 
| Norway | NO | 
| Oman | OM | 
| Palestine | PS | 
| Poland | PL | 
| Portugal | PT | 
| Qatar | QA | 
| Réunion | RE | 
| Romania | RO | 
| Russia | RU | 
| Rwanda | RW | 
| Saint Helena | SH | 
| San Marino | SM | 
| São Tomé and Príncipe | ST | 
| Saudi Arabia | SA | 
| Senegal | SN | 
| Serbia | RS | 
| Sierra Leone | SL | 
| Slovakia | SK | 
| Slovenia | SI | 
| Somalia | SO | 
| South Africa | ZA | 
| South Georgia and the South Sandwich Islands | GS | 
| South Sudan | SS | 
| Spain | ES | 
| Svalbard and Jan Mayen | SJ | 
| Sweden | SE | 
| Switzerland | CH | 
| Tanzania | TZ | 
| Togo | TG | 
| Tunisia | TN | 
| Turkey | TR | 
| Uganda | UG | 
| Ukraine | UA | 
| United Arab Emirates | AE | 
| Vatican City | VA | 
| Western Sahara | EH | 
| Yemen | YE | 
| Zambia | ZM | 
| Zimbabwe | ZW | 

## Countries where Regional resources are provisioned in Asia Pacific (Mumbai) (`ap-south-1`)
<a name="project-regions-ap-south-1"></a>


| Country name | Country code | 
| --- | --- | 
| Afghanistan | AF | 
| Bangladesh | BD | 
| Bhutan | BT | 
| British Indian Ocean Territory | IO | 
| Cambodia | KH | 
| India | IN | 
| Kazakhstan | KZ | 
| Kyrgyzstan | KG | 
| Laos | LA | 
| Malaysia | MY | 
| Maldives | MV | 
| Myanmar | MM | 
| Nepal | NP | 
| Seychelles | SC | 
| Singapore | SG | 
| Sri Lanka | LK | 
| Tajikistan | TJ | 
| Thailand | TH | 
| Turkmenistan | TM | 
| Uzbekistan | UZ | 
| Vietnam | VN | 

## Countries where Regional resources are provisioned in Asia Pacific (Tokyo) (`ap-northeast-1`)
<a name="project-regions-ap-northeast-1"></a>


| Country name | Country code | 
| --- | --- | 
| Guam | GU | 
| Japan | JP | 
| Marshall Islands | MH | 
| Micronesia | FM | 
| Northern Mariana Islands | MP | 
| Palau | PW | 
| Philippines | PH | 
| U.S. Minor Outlying Islands | UM | 

## Countries where Regional resources are provisioned in Asia Pacific (Sydney) (`ap-southeast-2`)
<a name="project-regions-apac"></a>


| Country name | Country code | 
| --- | --- | 
| American Samoa | AS | 
| Australia | AU | 
| Brunei | BN | 
| China | CN | 
| Christmas Island | CX | 
| Cocos (Keeling) Islands | CC | 
| Cook Islands | CK | 
| East Timor (Timor-Leste) | TL | 
| Fiji | FJ | 
| French Polynesia | PF | 
| Heard Island and McDonald Islands | HM | 
| Hong Kong | HK | 
| Indonesia | ID | 
| Kiribati | KI | 
| Macau | MO | 
| Mongolia | MN | 
| Nauru | NR | 
| New Caledonia | NC | 
| New Zealand | NZ | 
| Niue | NU | 
| Norfolk Island | NF | 
| Pakistan | PK | 
| Papua New Guinea | PG | 
| Pitcairn Islands | PN | 
| Samoa | WS | 
| Solomon Islands | SB | 
| South Korea | KR | 
| Taiwan | TW | 
| Tokelau | TK | 
| Tonga | TO | 
| Tuvalu | TV | 
| Vanuatu | VU | 
| Wallis and Futuna | WF | 