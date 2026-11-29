

# AWS enrichment reference

This section lists the values that AWS enrichment can return for a matched account. Use it as a reference when you read an account's enrichment or filter your accounts.

**Note**  
Enrichment values come from records of accounts in the AWS database and are returned as recorded. The value sets on this page describe the values we use for each field but are not guaranteed to be an exhaustive list. Because records are maintained over time and across regions, a field can occasionally contain a value outside these sets, such as a localized or legacy label, or be empty. Values may change as we update our records. Marketplace Engagement Score, Solution Score, Solution Category and Solution Sub-Category are signals we generate to help you plan. They are not a statement of an account's needs, intent or future purchases, and we don't guarantee any outcome resulting from their use.

## Segment
<a name="segment"></a>


| **Segment** | **Code** | **Definition** | 
| --- | --- | --- | 
| Strategic | STRAT | Highest revenue-potential customers. | 
| Enterprise | ENT | Large-to-medium customers, typically with significant legacy technology to modernize. | 
| Small & Medium Business | SMB | Smaller, often private organizations. | 
| Independent Software Vendor | ISV | Companies that develop, maintain, and sell software (B2B). | 
| Consulting Services & Distribution | CSD | System integrators, resellers, and distributors enabling customers to use the cloud. | 
| Startup | SUP | Early-stage companies. | 

## Company Size
<a name="company-size"></a>

Employee-count band, one of: 1-19 Employees, 20-99 Employees, 100-499 Employees, 500-999 Employees, 1,000-9,999 Employees, or 10,000 Employees or More. A small number of accounts can carry a legacy or differently-formatted band label.

## Sector
<a name="sector"></a>

Broad sector, one of: Profit, Not For Profit, or Government.

## Account Planning Qualification
<a name="account-planning-qualification"></a>


| **Value** | **Meaning** | 
| --- | --- | 
| Qualified | The account meets our criteria for joint account planning. You can request an account planning session with us for it. | 
| Not Qualified | The account does not currently qualify for account planning. This includes accounts we do not have enough information to assess. | 

## Marketplace Engagement Score and Solution Score
<a name="marketplace-engagement-score-and-solution-score"></a>


| **Field** | **Values and meaning** | 
| --- | --- | 
| Marketplace Engagement Score | High, Medium or Low. AWS's estimate of how likely the account is to engage through AWS Marketplace. | 
| Solution Score | High, Medium or Low. AWS's estimate of the account's propensity for the top recommended AWS solution (Solution Category and Sub-Category). | 

When sorted, these levels order High, then Medium, then Low, with empty values last.

## Eligible Programs
<a name="eligible-programs"></a>

The AWS partner programs the matched account is eligible for, as a list that can be empty. An account can qualify for one or more of: Partner-Led Sales Motion, Partner Greenfield Program (PGP), and Pioneer Credits Program.

## Solution Category and Solution Sub-Category
<a name="solution-category-and-solution-sub-category"></a>

The category and sub-category of the top recommended AWS solution for the account, provided alongside Solution Score. Solution Category is one of: Data & Analytics, DevOps, Security, IT Infrastructure, Business Applications, or Industry Solutions. Solution Sub-Category is a more specific solution within that category (for example, Data lakes within Data & Analytics); its value set is open-ended and it is returned on the account detail view. Any of these values can be absent.

## Geography
<a name="geography"></a>

Each account is placed in a four-level geographic territory hierarchy: Geo > Region > Sub-Region > Country. The Country to territory mapping appendix below maps every country to its Geo, Region, and Sub-Region.


| **Geo** | **Name** | **Countries mapped** | 
| --- | --- | --- | 
| APJ | Asia Pacific & Japan | 46 | 
| EMEA | Europe, Middle East & Africa | 141 | 
| GCR | Greater China Region | 3 | 
| LATAM | Latin America | 53 | 
| NAMER | North America | 2 | 

Region (22 values)


| **Region** | **Description** | 
| --- | --- | 
| ANZ | Australia and New Zealand | 
| ASEAN | Southeast Asia | 
| Brazil |  | 
| Canada |  | 
| China Mainland and Hong Kong | Mainland China and Hong Kong | 
| Europe-Central | Central & Eastern Europe | 
| Europe-North | Northern Europe | 
| Europe-South | Southern Europe (Italy, Spain, Portugal) | 
| France |  | 
| Germany |  | 
| India |  | 
| Israel |  | 
| Japan |  | 
| Korea |  | 
| MENAT | Middle East, North Africa and Turkey | 
| Mexico |  | 
| NOLA | Latin America North | 
| SOLA | Latin America South | 
| SSA | Sub-Saharan Africa | 
| Taiwan |  | 
| UKI | United Kingdom and Ireland | 
| United States |  | 

Sub-Region (41 values): Alps, ANZ, APU, Benelux, BOPE, Brazil, Canada, Caribbean, CEE, Central America, Chile, China, Colombia, France, Germany, Hong Kong, Iberia, India, Indonesia, Ireland, Israel, Italy, Japan, Korea, Malaysia, Mexico, Nordics, Philippines, RestOfASEAN, RestOfMENAT, RestOfSSA, Saudi Arabia, Singapore, South Africa, Taiwan, Thailand, Turkey, UAE, UK, United States, Vietnam.

Non-geographic territories. A small number of accounts are assigned to an AWS business-unit or vertical territory rather than a geographic one. For those accounts the same code is returned as the Geo, the Region, and the Sub-Region. These codes are AUTOMFG (Automotive and Manufacturing), ENERGY (Energy and Utilities), GFS (Global Financial Services), HCLS (Healthcare and Life Sciences), RCG (Retail and Consumer Goods), TELCO (Telecommunications), STRAT (Strategic), HOUSE (unassigned accounts), and the internal territory codes AS, GSP, GNSD, MES, and MNO.

## Industry, Tier-1
<a name="industry-tier-1"></a>

Industry is the Tier-1 classification. Each has Tier-2 sub-industries, listed in the Sub-industries appendix below.


| **Industry** | **Definition** | 
| --- | --- | 
| Advertising & Marketing | The Advertising & Marketing Technology Industry provides services to marketers and media companies that enable efficiency in advertising, audience measurement, customer analysis, marketing attribution, personalization, customer experience, and digital marketing. | 
| Aerospace & Satellite | The Aerospace Industry includes the design, manufacture, distribution, support, maintenance, and resale of aircraft, uncrewed aerial systems, satellites, and other products that use airspace and outer space to achieve their goals. It also includes industries that are focused on supporting aerospace enterprises. | 
| Agriculture | Customers in the global agriculture industry produce, process, distribute, and retail seed, crop protection and nutrients, crops, feed, fuel, fiber, livestock, equipment, and technology solutions globally. | 
| Automotive | The industry includes organizations involved in not only the design, development, manufacturing, marketing, regulation and selling of motor vehicles, but also providing transportation and mobility services to fleets, businesses, and consumers in a variety of four-, three-, and two-wheel options. | 
| Consumer Packaged Goods | Consumer Packaged Goods (CPG) industry also called Fast Moving Consumer Goods (FMCG) manufacturers brands that tend to be purchased frequently (that is water, eggs, shampoo) and are typically a low involvement purchase. Many FMCG have a short shelf life, either as a result of high consumer demand or because the product deteriorates rapidly. Some FMCGs, such as meat, fruits and vegetables, dairy products, and baked goods, are highly perishable. FMCG includes - Health & Beauty, Home Care / Food & Beverage / Footwear, Apparel & Accessories / Cigarette products. | 
| Defense & Intelligence | The Defense industry comprises organizations engaged in the security and safety of citizens and nations. This includes organizations that serve or regulate those establishments. | 
| Education | The Education Industry comprises organizations that provide instruction or training. This includes organizations that serve or regulate those establishments. | 
| Engineering, Construction & Real Estate | Engineering, Construction & Real Estate comprises organizations involved with the construction, alteration, engineering, lease or sale of the physical environment. This includes organizations that serve or regulate those establishments. | 
| Environmental Protection | Companies/Organizations that provide environmental remediation/protection services. | 
| Financial Services | Financial Services comprises establishments primarily engaged in financial transactions (transactions involving the creation, liquidation, or change in ownership of financial assets) and/or in facilitating financial transactions. This includes Banking, Securities and Insurance as well as the organizations that regulate or serve these institutions. | 
| Games | Organizations that develop, sell or license electronic games, lotteries or contests. This includes organizations that have oversight or serve these establishments. | 
| General Public Services | General administration in International, National, State, and Local government, acquisition of goods and services, training and assistance programs, and voter and election systems. | 
| Healthcare | Healthcare provides goods and services to treat patients with curative, preventive, rehabilitative, and palliative care. This includes organizations that have oversight or serve these establishments. | 
| Hi Tech, Electronics, & Semiconductor | The Hi Tech, Electronics, and Semiconductor Industry comprises of Electronic Manufacturing Services (EMS) providers, consumer electronics makers, Original Equipment Manufacturers (OEMs), integrated semiconductor companies, fabless semiconductor companies, and semiconductor foundry and packaging companies. | 
| Hospitality | The Hospitality industry includes lodging, event planning, theme parks, cruise line, restaurants and other establishments or services within the tourism industry. | 
| Justice & Public Safety | Government agencies and other entities that support and deliver correctional, emergency management, fire protections, judicial/legal, police protections, and other community services. | 
| Life Sciences | Life Sciences encompass organizations in the fields of biotechnology, pharmaceuticals, biomedical technologies, life systems technologies, nutraceuticals, cosmeceuticals, food processing, environmental, biomedical devices, and organizations and institutions that devote the majority of their efforts in the various stages of research, development, technology transfer and commercialization. | 
| Manufacturing | The Manufacturing Industry comprises organizations involved in the fabrication, processing, or preparation of products from raw materials and commodities. This excludes items manufactured for specific industries such as communications equipment. Those organizations are classed with the industry they serve. | 
| Media & Entertainment | The media and entertainment industry consists of film, print, radio, television, sports and cultural institutions such as libraries and museums. | 
| Mining & Minerals | The Mining and Minerals industry comprises companies involved in the exploration, extraction, processing and delivery of metals and minerals, as well as companies providing equipment, technology, and services involved in support thereof. | 
| Energy - Oil & Gas | The Energy - Oil & Gas industry comprises organizations involved in the exploration, extraction, refining, transporting, and marketing of petroleum products. This includes organizations that serve or regulate those establishments. | 
| Energy - Power & Utilities | The Energy - Power & Utilities industry comprises organizations involved in the generation, transmission, distribution and sale of electric, natural gas, water and other regulated utility operations. This includes organizations that serve or regulate those establishments. | 
| Professional Services | The Professional Services industry comprises organizations that provide customized, knowledge-based services to clients. This includes legal, accounting and consulting, as well as those establishments that provide services or oversight. Organizations the provide service that are highly targeted at a single industry, such as Real Estate Consulting, are categorized with that industry. | 
| Restaurants & Food Tech | Brand owners and operators across all dining formats (quick service, fast casual, full-service, fine dining, and virtual brands), together with catering, foodservice and distribution, the food-technology platforms that serve them, and delivery marketplaces. | 
| Retail & Wholesale | The Retail Trade sector comprises establishments engaged in retailing merchandise, generally without transformation, and rendering services incidental to the sale of merchandise. The retailing process is the final step in the distribution of merchandise; retailers are, therefore, organized to sell merchandise in small quantities to the general public. This sector comprises two main types of retailers: store and nonstore retailers. | 
| Social Services | Services and benefits including housing, food supplement, economic assistance provided to persons and households due to loss of earnings during inability to work (whether due to sickness, old age, unemployment, and so on). | 
| Software & Internet | Software & Internet comprises organizations involved in the development, maintenance and publication of general software. The industry also includes networking and storage. This does not include software that is highly targeted at a single industry, those are categorized with that industry. | 
| Telecommunications | The Telecommunications industry comprises organizations that provide telecommunications, telephone and internet and the services or oversight related to those activities. | 
| Transportation & Logistics | The Transportation & Logistics Industries are organizations involved in the transportation and storage of cargo, materials or goods by rail, air, water or road, including commercial postal services. (Note: government-run postal services are included in General Public Services) This includes organizations that serve or regulate those establishments. | 
| Travel | The ecosystem of businesses and organizations that a traveler would use, engage, or is supported by, when dreaming, planning, booking, and experiencing the movement from distant locations for Tourism or Business purposes. | 

## Appendix: Country to territory mapping
<a name="enrichment-country-mapping"></a>

Each country maps to one Geo, Region, and Sub-Region.


| **Country** | **Geo** | **Region** | **Sub-Region** | 
| --- | --- | --- | --- | 
| Afghanistan | EMEA | MENAT | RestOfMENAT | 
| Albania | EMEA | Europe-Central | CEE | 
| Algeria | EMEA | MENAT | RestOfMENAT | 
| American Samoa | LATAM | NOLA | Caribbean | 
| Andorra | EMEA | Europe-South | Iberia | 
| Angola | EMEA | SSA | RestOfSSA | 
| Anguilla | LATAM | NOLA | Caribbean | 
| Antarctica | APJ | ANZ | ANZ | 
| Antigua and Barbuda | LATAM | NOLA | Caribbean | 
| Argentina | LATAM | SOLA | APU | 
| Armenia | EMEA | Europe-Central | CEE | 
| Aruba | LATAM | NOLA | Caribbean | 
| Australia | APJ | ANZ | ANZ | 
| Austria | EMEA | Europe-Central | Alps | 
| Azerbaijan | EMEA | Europe-Central | CEE | 
| Bahamas | LATAM | NOLA | Caribbean | 
| Bahrain | EMEA | MENAT | RestOfMENAT | 
| Bangladesh | APJ | India | India | 
| Barbados | LATAM | NOLA | Caribbean | 
| Belarus | EMEA | Europe-Central | CEE | 
| Belgium | EMEA | Europe-North | Benelux | 
| Belize | LATAM | NOLA | Central America | 
| Benin | EMEA | SSA | RestOfSSA | 
| Bermuda | LATAM | NOLA | Caribbean | 
| Bhutan | APJ | India | India | 
| Bolivia | LATAM | NOLA | BOPE | 
| Bonaire, Sint Eustatius and Saba | LATAM | NOLA | Caribbean | 
| Bosnia and Herzegovina | EMEA | Europe-Central | CEE | 
| Botswana | EMEA | SSA | RestOfSSA | 
| Bouvet Island | EMEA | SSA | RestOfSSA | 
| Brazil | LATAM | Brazil | Brazil | 
| British Indian Ocean Territory (the) | APJ | ASEAN | RestOfASEAN | 
| Brunei Darussalam | APJ | ASEAN | Malaysia | 
| Bulgaria | EMEA | Europe-Central | CEE | 
| Burkina Faso | EMEA | SSA | RestOfSSA | 
| Burundi | EMEA | SSA | RestOfSSA | 
| Cambodia | APJ | ASEAN | Vietnam | 
| Cameroon | EMEA | SSA | RestOfSSA | 
| Canada | NAMER | Canada | Canada | 
| Cape Verde | EMEA | SSA | RestOfSSA | 
| Cayman Islands | LATAM | NOLA | Caribbean | 
| Central African Republic | EMEA | SSA | RestOfSSA | 
| Chad | EMEA | SSA | RestOfSSA | 
| Chile | LATAM | SOLA | Chile | 
| China | GCR | China Mainland and Hong Kong | China | 
| Colombia | LATAM | NOLA | Colombia | 
| Comoros | EMEA | SSA | RestOfSSA | 
| Congo | EMEA | SSA | RestOfSSA | 
| Costa Rica | LATAM | NOLA | Central America | 
| Cote d'Ivoire | EMEA | SSA | RestOfSSA | 
| Croatia | EMEA | Europe-Central | CEE | 
| Cuba | LATAM | NOLA | Caribbean | 
| Curacao | LATAM | NOLA | Caribbean | 
| Cyprus | EMEA | Europe-Central | CEE | 
| Czech Republic | EMEA | Europe-Central | CEE | 
| Democratic Republic of the Congo | EMEA | SSA | RestOfSSA | 
| Denmark | EMEA | Europe-North | Nordics | 
| Djibouti | EMEA | SSA | RestOfSSA | 
| Dominica | LATAM | NOLA | Caribbean | 
| Dominican Republic | LATAM | NOLA | Caribbean | 
| Ecuador | LATAM | NOLA | BOPE | 
| Egypt | EMEA | MENAT | RestOfMENAT | 
| El Salvador | LATAM | NOLA | Central America | 
| Equatorial Guinea | EMEA | SSA | RestOfSSA | 
| Eritrea | EMEA | SSA | RestOfSSA | 
| Estonia | EMEA | Europe-North | Nordics | 
| Eswatini | EMEA | SSA | RestOfSSA | 
| Ethiopia | EMEA | SSA | RestOfSSA | 
| Falkland Islands | LATAM | SOLA | APU | 
| Faroe Islands (the) | EMEA | Europe-North | Nordics | 
| Fiji | APJ | ANZ | ANZ | 
| Finland | EMEA | Europe-North | Nordics | 
| France | EMEA | France | France | 
| French Guiana | LATAM | NOLA | Central America | 
| French Polynesia | APJ | ANZ | ANZ | 
| French Southern Territories | EMEA | France | France | 
| Gabon | EMEA | SSA | RestOfSSA | 
| Gambia | EMEA | SSA | RestOfSSA | 
| Georgia | EMEA | Europe-Central | CEE | 
| Germany | EMEA | Germany | Germany | 
| Ghana | EMEA | SSA | RestOfSSA | 
| Gibraltar | EMEA | UKI | UK | 
| Greece | EMEA | Europe-Central | CEE | 
| Greenland | EMEA | Europe-North | Nordics | 
| Grenada | LATAM | NOLA | Caribbean | 
| Guadeloupe | LATAM | NOLA | Caribbean | 
| Guam | APJ | ASEAN | RestOfASEAN | 
| Guatemala | LATAM | NOLA | Central America | 
| Guernsey | EMEA | UKI | UK | 
| Guinea | EMEA | SSA | RestOfSSA | 
| Guinea-Bissau | EMEA | SSA | RestOfSSA | 
| Guyana | LATAM | NOLA | Caribbean | 
| Haiti | LATAM | NOLA | Caribbean | 
| Holy See | EMEA | Europe-South | Italy | 
| Honduras | LATAM | NOLA | Central America | 
| Hong Kong | GCR | China Mainland and Hong Kong | Hong Kong | 
| Hungary | EMEA | Europe-Central | CEE | 
| Iceland | EMEA | Europe-North | Nordics | 
| India | APJ | India | India | 
| Indonesia | APJ | ASEAN | Indonesia | 
| Iran | EMEA | MENAT | RestOfMENAT | 
| Iraq | EMEA | MENAT | RestOfMENAT | 
| Ireland | EMEA | UKI | Ireland | 
| Isle of Man | EMEA | UKI | UK | 
| Israel | EMEA | Israel | Israel | 
| Italy | EMEA | Europe-South | Italy | 
| Jamaica | LATAM | NOLA | Caribbean | 
| Japan | APJ | Japan | Japan | 
| Jersey | EMEA | UKI | UK | 
| Jordan | EMEA | MENAT | RestOfMENAT | 
| Kazakhstan | EMEA | Europe-Central | CEE | 
| Kenya | EMEA | SSA | RestOfSSA | 
| Kiribati | APJ | ANZ | ANZ | 
| Korea | APJ | Korea | Korea | 
| Kosovo | EMEA | Europe-Central | CEE | 
| Kuwait | EMEA | MENAT | RestOfMENAT | 
| Kyrgyzstan | EMEA | Europe-Central | CEE | 
| Laos | APJ | ASEAN | Vietnam | 
| Latvia | EMEA | Europe-North | Nordics | 
| Lebanon | EMEA | MENAT | RestOfMENAT | 
| Lesotho | EMEA | SSA | RestOfSSA | 
| Liberia | EMEA | SSA | RestOfSSA | 
| Libya | EMEA | MENAT | RestOfMENAT | 
| Liechtenstein | EMEA | Europe-Central | Alps | 
| Lithuania | EMEA | Europe-North | Nordics | 
| Luxembourg | EMEA | Europe-North | Benelux | 
| Macau | GCR | China Mainland and Hong Kong | Hong Kong | 
| Madagascar | EMEA | SSA | RestOfSSA | 
| Malawi | EMEA | SSA | RestOfSSA | 
| Malaysia | APJ | ASEAN | Malaysia | 
| Maldives | APJ | India | India | 
| Mali | EMEA | SSA | RestOfSSA | 
| Malta | EMEA | Europe-Central | CEE | 
| Marshall Islands | APJ | ANZ | ANZ | 
| Martinique | LATAM | NOLA | Caribbean | 
| Mauritania | EMEA | SSA | RestOfSSA | 
| Mauritius | EMEA | SSA | RestOfSSA | 
| Mayotte | EMEA | France | France | 
| Mexico | LATAM | Mexico | Mexico | 
| Micronesia | APJ | ANZ | ANZ | 
| Moldova | EMEA | Europe-Central | CEE | 
| Monaco | EMEA | France | France | 
| Mongolia | EMEA | Europe-Central | CEE | 
| Montenegro | EMEA | Europe-Central | CEE | 
| Montserrat | LATAM | NOLA | Caribbean | 
| Morocco | EMEA | MENAT | RestOfMENAT | 
| Mozambique | EMEA | SSA | RestOfSSA | 
| Myanmar | APJ | ASEAN | Vietnam | 
| Namibia | EMEA | SSA | RestOfSSA | 
| Nauru | APJ | ANZ | ANZ | 
| Nepal | APJ | India | India | 
| Netherlands | EMEA | Europe-North | Benelux | 
| New Caledonia | APJ | ASEAN | RestOfASEAN | 
| New Zealand | APJ | ANZ | ANZ | 
| Nicaragua | LATAM | NOLA | Central America | 
| Niger | EMEA | SSA | RestOfSSA | 
| Nigeria | EMEA | SSA | RestOfSSA | 
| Niue | APJ | ANZ | ANZ | 
| Norfolk Island | APJ | ANZ | ANZ | 
| North Macedonia | EMEA | Europe-Central | CEE | 
| Northern Ireland | EMEA | UKI | UK | 
| Northern Mariana Islands | APJ | ASEAN | RestOfASEAN | 
| Norway | EMEA | Europe-North | Nordics | 
| Oman | EMEA | MENAT | RestOfMENAT | 
| Pakistan | APJ | ASEAN | Malaysia | 
| Palau | APJ | ANZ | ANZ | 
| Palestinian Territories | EMEA | MENAT | RestOfMENAT | 
| Panama | LATAM | NOLA | Central America | 
| Papua New Guinea | APJ | ANZ | ANZ | 
| Paraguay | LATAM | SOLA | APU | 
| Peru | LATAM | NOLA | BOPE | 
| Philippines | APJ | ASEAN | Philippines | 
| Pitcairn | APJ | ANZ | ANZ | 
| Poland | EMEA | Europe-Central | CEE | 
| Portugal | EMEA | Europe-South | Iberia | 
| Puerto Rico | LATAM | NOLA | Caribbean | 
| Qatar | EMEA | MENAT | RestOfMENAT | 
| Romania | EMEA | Europe-Central | CEE | 
| Russia | EMEA | Europe-Central | CEE | 
| Rwanda | EMEA | SSA | RestOfSSA | 
| Réunion | EMEA | SSA | RestOfSSA | 
| Saint Barthélemy | LATAM | NOLA | Caribbean | 
| Saint Helena, Ascension and Tristan da Cunha | EMEA | SSA | RestOfSSA | 
| Saint Kitts and Nevis | LATAM | NOLA | Caribbean | 
| Saint Lucia | LATAM | NOLA | Caribbean | 
| Saint Martin (French part) | LATAM | NOLA | Caribbean | 
| Saint Pierre and Miquelon | EMEA | France | France | 
| Saint Vincent and the Grenadines | LATAM | NOLA | Caribbean | 
| San Marino | EMEA | Europe-South | Italy | 
| Sao Tome and Principe | EMEA | SSA | RestOfSSA | 
| Saudi Arabia | EMEA | MENAT | Saudi Arabia | 
| Senegal | EMEA | SSA | RestOfSSA | 
| Serbia | EMEA | Europe-Central | CEE | 
| Seychelles | EMEA | SSA | RestOfSSA | 
| Sierra Leone | EMEA | SSA | RestOfSSA | 
| Singapore | APJ | ASEAN | Singapore | 
| Sint Maarten (Dutch part) | LATAM | NOLA | Caribbean | 
| Slovakia | EMEA | Europe-Central | CEE | 
| Slovenia | EMEA | Europe-Central | CEE | 
| Solomon Islands | APJ | ANZ | ANZ | 
| Somalia | EMEA | SSA | RestOfSSA | 
| South Africa | EMEA | SSA | South Africa | 
| South Georgia and the South Sandwich Islands | LATAM | SOLA | APU | 
| South Sudan | EMEA | SSA | RestOfSSA | 
| Spain | EMEA | Europe-South | Iberia | 
| Sri Lanka | APJ | India | India | 
| Sudan | EMEA | SSA | RestOfSSA | 
| Suriname | LATAM | NOLA | Caribbean | 
| Swaziland | EMEA | SSA | RestOfSSA | 
| Sweden | EMEA | Europe-North | Nordics | 
| Switzerland | EMEA | Europe-Central | Alps | 
| Syria | EMEA | MENAT | RestOfMENAT | 
| Taiwan | APJ | Taiwan | Taiwan | 
| Tajikistan | EMEA | Europe-Central | CEE | 
| Tanzania | EMEA | SSA | RestOfSSA | 
| Thailand | APJ | ASEAN | Thailand | 
| Timor-Leste | APJ | ASEAN | RestOfASEAN | 
| Togo | EMEA | SSA | RestOfSSA | 
| Tokelau | APJ | ANZ | ANZ | 
| Tonga | APJ | ANZ | ANZ | 
| Trinidad and Tobago | LATAM | NOLA | Caribbean | 
| Tunisia | EMEA | MENAT | RestOfMENAT | 
| Turkey | EMEA | MENAT | Turkey | 
| Turkmenistan | EMEA | Europe-Central | CEE | 
| Turks and Caicos Islands | LATAM | NOLA | Caribbean | 
| Tuvalu | APJ | ANZ | ANZ | 
| Uganda | EMEA | SSA | RestOfSSA | 
| Ukraine | EMEA | Europe-Central | CEE | 
| United Arab Emirates | EMEA | MENAT | UAE | 
| United Kingdom | EMEA | UKI | UK | 
| United States | NAMER | United States | United States | 
| United States Minor Outlying Islands (the) | APJ | ASEAN | RestOfASEAN | 
| Uruguay | LATAM | SOLA | APU | 
| Uzbekistan | EMEA | Europe-Central | CEE | 
| Vanuatu | APJ | ANZ | ANZ | 
| Venezuela | LATAM | NOLA | Caribbean | 
| Vietnam | APJ | ASEAN | Vietnam | 
| Virgin Islands (British) | LATAM | NOLA | Caribbean | 
| Virgin Islands (U.S.) | LATAM | NOLA | Caribbean | 
| Wallis and Futuna | APJ | ASEAN | RestOfASEAN | 
| Western Sahara | EMEA | SSA | RestOfSSA | 
| Yemen | EMEA | MENAT | RestOfMENAT | 
| Zambia | EMEA | SSA | RestOfSSA | 
| Zimbabwe | EMEA | SSA | RestOfSSA | 
| Åland Islands | EMEA | Europe-North | Nordics | 

## Appendix: Sub-industries
<a name="enrichment-sub-industry"></a>

The sub-industries that AWS enrichment can return, grouped by their Tier-1 industry. Definitions, where shown, are from the AWS Industry Taxonomy; sub-industries without a definition here are listed by name.

### Advertising & Marketing
<a name="subind-advertising-marketing"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Advertising & Marketing Technology - Other | Other Advertising & Marketing companies that don't currently fall into a defined sub-industry. | 
| Advertising Technology | Advertising Technology (AdTech) companies enable the buying and selling of advertising across consumer channels, providing services such as ad serving, real-time bidding, ad targeting, audience segmentation, ad optimization, ad verification, yield optimization, campaign management, advertising analytics, and integration with demand-side platforms (DSP) to provide supply at scale. | 
| Marketing Technology | Marketing Technology (MarTech) platforms enable marketers to manage content, develop campaign automation, analyze customer experiences, and reach customers with personalized messages across channels. This segment includes multichannel marketing hubs, as well as content management, email marketing, social marketing, personalization engines, digital asset management, mobile marketing, and marketing analytics. | 
| Social Networks | Companies that provide dedicated websites or other applications to enable consumers, publishers/media companies, and marketers to communicate with each other by posting information, comments, messages, videos, images, and so on Social Networks customers generate revenue from the integration of advertising with social media content. | 

Additional sub-industries in this group:
+ Advertiser Solution Providers
+ Agencies
+ Marketing Data & Analytics Platforms
+ Publisher Solution Providers

### Aerospace & Satellite
<a name="subind-aerospace-satellite"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Aerospace & Satellite - Other | Other Aerospace & Satellite companies that don't currently fall into a defined sub-industry. | 
| Aerospace & Satellite Independent Software Vendor (ISV) | Technology providers who develop, maintain and market technology solutions addressing the needs of Aerospace & Satellite entities. | 
| Commercial & Civil Aviation | Private companies that design, manufacture, and service commercial aircraft, business jets, helicopters, personal aircraft, uncrewed aerial vehicles, and their subsystems and components such as engines, flight controls, avionics, parts, and raw materials. | 
| Earth Observation & Remote Sensing | The gathering of information about the physical, chemical, and biological systems of the planet Earth. Data is acquired from space using one of more of these sensors: electro-optical (EO), infrared (IR), synthetic aperture radar (SAR), multi-spectral (3-10 bands w/descriptive title, for example IR, ultraviolet, visible), hyperspectral (100s or 1000s of bands). | 
| Geospatial Analysis | Analyzing data collected in space, on the ground, in the air, or any fusion thereof for insights. Geospatial data is about objects, events, or phenomena that have a location on the surface of the earth. The location may be static in the short-term (for example , the location of a road, an earthquake), or dynamic (for example , a moving vehicle or pedestrian, the spread of an infectious disease). | 
| Geosynchronous Equatorial Orbit (GEO) / Medium Earth Orbit (MEO) Satellite Service Operator | Build and operate constellations in Geosynchronous Equatorial Orbit (GEO) / Medium Earth Orbit (MEO) including sub-systems. Outputs provide services, especially communications, where they can offer increased performance to remote areas, such as cruises, commercial maritime, aero, offshore platforms, network backhaul in difficult terrain, and humanitarian relief operations. | 
| Ground Defense | Manufacture of tanks, tactical vehicles, transports, and related platforms and systems such as communications, computers, and electronics. It also includes the manufacture of armaments, ordinance, small and light arms, and related components and supplies. | 
| Military Aircraft | Manufacture of combat and non-combat aircraft and related systems including transports, fighter aircraft, patrol aircraft, bombers, helicopters, uncrewed aerial systems, and other platforms. This Sub-industry also includes the design and manufacture of specialized avionics, radars, engines, guidance-and-control systems, reconnaissance and surveillance systems, and navigation systems. | 
| Services | Service for logistics & maintenance, technical support and training, communications support, and engineering support in to commercial and government entities. | 
| Shipbuilding | Companies that manufacture and service military seagoing vessels, including submarines, destroyers, aircraft carriers, cruisers, cutters, transports and amphibious assault and transport ships. | 
| Space Systems | Design, manufacture and operation of space launch vehicles, satellites, spacecraft and ground systems for both the commercial and government end-use markets. Also includes space-based infrastructure design and development, such as asteroid mining, in-space manufacturing, space debris removal, and orbital refueling. Includes Launch, Propulsion, and Infrastructure, as well as Human Space Flight / Exploration. | 

### Agriculture
<a name="subind-agriculture"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Ag Retailers / Equipment Dealers | supply farmers and ranchers with crop inputs, feed, equipment, technology, and consultative services such as crop scouting, soil testing, field mapping, custom planting and application plans. | 
| AgTech | Hardware, software, and analytics companies that design and sell sensors, drones, robots, Farm Management Information Systems (FMIS), imagery solutions, and online marketplaces for buying farm inputs and marketing crops. Agricultural data analytics, robots, drones, sensors, Internet of Things (IoT) monitoring, farm equipment sharing, efficient irrigation systems, soil and crop tech, smart phenotyping, satellite imagery. Off-farm delivery, crop waste reuse, food waste reuse and reduction, shelf-life enhancing and monitoring. Includes: Crop Efficiency, Monitoring, & Protection, Agriculture Ecommerce | 
| Agriculture - Other | Other Agriculture companies that don't currently fall into a defined sub-industry. | 
| Alternative Proteins | Plant-based meat and egg substitution, sustainable protein, genome engineering, livestock genetics, macro-nutrient products. | 
| Commodity Traders | Market, trade, store, and transport agriculture commodities globally. | 
| Contained Farming / Indoor Farming | Smart indoor agriculture, vertical farming, contained farming data and tech platforms, light-emitting diode (LED) lighting, aqua- and hydroponics. | 
| Crop Inputs | Develop, manufacture, and sell seed, crop protection, and fertilizer; manage Research and Development (R&D) programs to identify, test, and ultimately, market, genetic traits and molecules to improve crop health, resiliency, and therefore, yields. | 
| Farmers, Ranchers | Producers of crops, livestock, and other commodities that are grown. | 
| Food Processors | Aggregate, transport, and refine harvested crops or livestock into ingredients for Consumer Packaged Goods (CPG) companies or products with their own consumer-facing brands. | 
| Forestry | Establish, managing, harvest, and process, trees and associated resources. | 
| Original Equipment Manufacturers (OEMs) | Design and manufacture equipment for tilling, spraying, planting, harvesting, irrigating, and other in-field applications. | 

### Automotive
<a name="subind-automotive"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| AutoTech | Startups and Technology companies that are working in the broader automotive and mobility ecosystem offering new automotive business models and automotive innovations such as autonomous driving/ADAS, electric vehicle development including batteries, standard and high-definition (HD) mapping, connected vehicle/mobility services, on-line vehicle retailing, and vehicle retailing technologies. | 
| Automotive - Other | Other Automotive companies that don't currently fall into a defined sub-industry. | 
| Automotive eCommerce & Marketplaces | Marketplaces and other solutions to enable and facilitate new and used vehicle purchasing, vehicle rental and leasing, as well financing. Includes: Autonomous Driving & Sensor Tech | 
| Dealer | Companies that own and operate retail stores that market, sell/distribute, and service new and used cars. It also includes management and service of vehicle fleets. | 
| Original Equipment Manufacturer (OEM) | Companies that are involved in the design, development, manufacturing, marketing, sales, financing, and servicing of light vehicles (light vehicles include passenger cars and light commercial vehicles including combustion engine or electric), heavy-duty trucks, busses, motorcycles including All-Terrain Vehicles (ATVs), and scooters. Light commercial vehicles and heavy duty trucks are motor vehicles with at least four wheels, used for the carriage of goods. Motorcycles, ATVs and scooters with at least two wheels for use in both on and off-road situations. Includes: Electric Vehicle Design & Manufacturing | 
| Supplier | Companies that design, develop, manufacture, sell, and supply components and systems for use by automotive light vehicles, light commercial vehicles, heavy duty trucks, busses, motorcycles, All-Terrain Vehicles (ATVs) and scooter manufacturers. | 

### Consumer Packaged Goods
<a name="subind-consumer-packaged-goods"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Consumer Durables | Consumer Packaged Goods (CPG) Consumer Durables include companies that manufacture product with 2\+ year lifespan and are not replaced frequently. Consumer durables include products categories such as sporting goods, furniture, consumer electronics, appliances and toys. | 
| Consumer Packaged Goods - Other | Other Consumer Packaged Goods companies that don't currently fall into a defined sub-industry. | 
| Consumer Packaged Goods Technology | Technology Suppliers are Independent Software Vendors (ISVs) and System Integrators (SIs) that cater predominately to the Consumer Packaged Goods (CPG) market. These companies provide technology solutions such as consumer insights, media analytics, demand planning, Direct to consumer and product research. | 
| Fashion & Apparel | Companies that focus on the manufacturing, marketing, and sales of shoes and apparel for men, women and children. This also includes luxury fashion accessories like handbags. | 
| Food & Beverage | Companies that process and produce food products that include fresh foods and canned/packaged foods. The Beverage subsector includes alcoholic drinks and non alcoholic drinks-juices, water, soft drinks, coffee, tea. | 
| Health & Beauty, Home Care | Companies that manufacture beauty care products such as hair care, skin care, cosmetic and perfumes. Consumer health care companies manufacture personal hygiene products such as deodorants, feminine care, baby care and oral care. Which includes home care companies that make products for laundry, paper towels, sanitizers and air fresheners. | 

### Defense & Intelligence
<a name="subind-defense-intelligence"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Civil | Homeland defense | 
| Defense & Intelligence - Other | Other Defense & Intelligence companies that don't currently fall into a defined sub-industry. | 
| Foreign Military Aid | Country to country military sales | 
| Intelligence Community | National Security organizations dealing with information superiority, analysis and reconnaissance | 
| Military | Military and national protection; research, development, design and manufacturing of weapons systems. | 
| Security & Safety | Organizations engaged in the security and safety of citizens and nations. This includes organizations that serve or regulate those establishments. | 

### Education
<a name="subind-education"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| EdTech & Education Publishers | Companies providing educational solutions including those used in self-directed learning. Technology customers where the majority of the business is targeted at serving education entities and students/parents pursing or enhancing their education. Includes: Online Education & Courses, Learning Management Systems, Immersive Learning, and Adaptive Learning Platforms, Education Publishers | 
| Government Educational Bodies | Institutions that provide educational learning for pre-k through 12th grade, government owned education ministries, and state boards of education. | 
| Higher Education | Higher education organizations. Includes colleges, universities, public / private schools, and institutions designed to provide education beyond high school. | 
| Primary & K-12 | Accredited programs prior to entering higher education. Public and Private institutions that provide academic learning for pre-k through 12th grade. Includes early learning institutions and pre-k learning centers. | 
| Research Institutes | Dedicated academic research institutions, and national/regional compute centers providing facilities to universities. | 
| Vocational EDU | Vocational education is education that prepares people to work as a technician or to take up employment in a skilled craft or trade as a trades-person or artisan. Vocational Education can also be seen as that type of education given to an individual to prepare that individual to be gainfully employed or self-employed with requisite skill. Vocational education can take place at the post-secondary, further education, or higher education level and can interact with the apprenticeship system. | 

### Energy - Oil & Gas
<a name="subind-energy-oil-gas"></a>

Sub-industries:
+ Downstream Oil & Gas Operations
+ Energy - Oil & Gas - Other
+ Energy - Oil & Gas Independent Software Vendors (ISVs)
+ Independent Oil & Gas Company
+ International Oil Company (IOC)
+ Midstream Oil & Gas Operations
+ National Oil Company (NOC)
+ Oilfield Services
+ Unconventional Reservoirs & Companies

### Energy - Power & Utilities
<a name="subind-energy-power-utilities"></a>

Sub-industries:
+ Energy - Power & Utilities - Other
+ Energy Efficiency
+ Independent Power & Renewable Electricity Producers (IPP)
+ Power & Utility ISV & Solution Providers
+ Utilities - Diversified
+ Utilities - Electric
+ Utilities - Natural Gas
+ Utilities - Water & Others
+ Utility Services & Equipment

### Engineering, Construction & Real Estate
<a name="subind-engineering-construction-real-estate"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Commercial Construction | General Contractors, Engineer, Procure, Construct (EPC) /Design Build, Specialty Contractors, and Heavy Civil/Infrastructure Contractors | 
| Design & Engineering Services | Companies that provide engineering and design services related to Architecture, Civil, Construction, Environmental, Interior, Landscape, Mechanical, and Traffic engineering. | 
| Engineering, Construction & Real Estate - Other | Other Engineering, Construction & Real Estate companies that don't currently fall into a defined sub-industry. | 
| Engineering, Construction & Real Estate Independent Software Vendors (ISVs) | Technology companies which develop, maintain and market solutions for the design, construction, maintenance, and leasing of built assets. Includes: Real Estate eCommerce & Marketplace, Property Information & Management Tools, Home Automation / Smart Home | 
| Nonprofit Organization (NPO) Housing | Community development corporations (CDC), national and regional non-profit housing organizations whose mission is to provide for the needy, the elderly, working households, and others that the private housing market does not adequately serve. | 
| Real Estate & Real Estate Services | Includes both commercial, Real Estate Investment Trust (REIT) Residential Property Management, and Service Providers to this industry (that is Maintenance Firms). | 
| Residential Construction | Homebuilders and subcontractors that support Residential Construction. | 
| Workspace | Workspace refers to premises (either private or public), provided to help new businesses to establish themselves. These typically provide not only physical space and utilities but also administrative services and links to support and finance organizations, as well as peer support among the tenants. | 

### Environmental Protection
<a name="subind-environmental-protection"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Climate Tech | ClimateTech companies develop technologies to help mitigate or adapt to the effects of climate change. Also included, CleanTech companies develop technologies that reduce the environmental impact of human activities or reduce the amount of natural resources consumed through such activities. Includes renewable energies so there is some overlap with Energy. Includes: Climate & Earth Data Generation companies | 
| Environmental Protection - Other | Other Environmental Protection companies that don't currently fall into a defined sub-industry. | 
| Pollution Management | Air/land/water pollution abatement, hazardous waste including pesticides remediation, water treatment, water waste, producing industrial water, filtration technologies, water monitoring, and irrigation. Includes: Water Pollution Management & Conservation, Carbon Transparency & Capture/Utilization companies that focus on removal and utilization of greenhouse gasses from the atmosphere; systems for monitoring and managing carbon footprint of organizations or governments | 
| Research & Development (R&D) Protection | Universities, National Laboratories, and commercial entities focused on environmental control and pollution abatement Research and Development (R&D). | 
| Waste Management | Trash management including recycling. | 

### Financial Services
<a name="subind-financial-services"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Banking | Organizations performing banking functions (including central banking such as issuing currency, managing the Nation's money supply and international reserves, holding deposits that represent the reserves of other banks and other central banks, and acting as a fiscal agent for the central, Credit Intermediation and Related Activities) Includes: Lending & Credit - Lending, underwriting, and/or financing platforms that serve consumers or small businesses, including real estate, mortgage, and auto loans. | 
| Capital Markets/Securities | Organizations involved in issuance of, buying, selling, offering, settling or clearing of securities and derivatives. This category additional includes those regulatory agencies responsible for supervision of these markets. | 
| Cryptocurrency | A company that primarily conducts business activities related to cryptocurrencies and their underlying blockchain technology. This includes blockchain development firms, cryptocurrency mining operations, crypto wallet providers, crypto payment processors, and cryptocurrency investment firms. | 
| Financial Information Providers | Organizations involved in the creation or distribution of information primarily used for the creation of financial products or to facilitate an investment decision. | 
| Financial Services - Other | Other Financial Services companies that don't currently fall into a defined sub-industry. | 
| Financial Services Independent Software Vendors (ISVs) | Financial technology provider companies which develop, maintain, and market solutions. Includes: Entities that use internet, blockchain, and software technologies to offer or facilitate financial services traditionally offered by banks, and enable personal financial education and management. Includes: Personal Financial Management Software - Tools to manage bills and track personal and/or credit accounts Includes: Business Financial Management Software - Payroll, accounting, tax, and expense management solutions for businesses. | 
| Government Financial Agencies | Agencies and/or entities that support and deliver tax assessment and collection, accounting, auditing, budgeting, purchasing, custody of funds, and other finance activities. | 
| Insurance | Life Insurance carriers that sell and service life insurance products (term life, whole life, variable annuities) and group insurance (employee insurance, supplemental insurance, accidental death & dismemberment, and so on). General Insurance carriers that sell property & casualty insurance products (auto, home, commercial, workers compensation, program, business owners, excess & surplus, specialty). Misc. Insurance carriers to insurance carriers; used to offload risk; intermediaries that sell insurance products and sit between the policyholder and the insurance carrier; miscellaneous insurance firms that provide niche policies/products, such as title insurance, warranty insurance, and so on | 
| Payments | Organization that processes, verify, and accept or decline credit or payment transactions. | 

### Games
<a name="subind-games"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Betting & Gaming Land-based Operators | Operator who owns a physical location where legal wagering occurs outside of casino resorts. This includes tribal casinos, horseracing tracks, dog racing tracks, motor sports tracks, jai-alai, off track betting, riverboat casinos, and any stand-alone brick-and-mortar venue that allows for regulated gaming. | 
| Betting & Gaming Online Operators | Online licensed commercial or B2C operators who accept wagers from players or facilitate wagers between players. | 
| Game Developer | Customer whose main business is focused on the production / development of game content. | 
| Game Publishing & Operations | Customer whose main business is focused on publishing & operating games. | 
| Game Services & Technology | Customer whose main business are providing backend services, consultation or specialized game specific technology. | 
| GameTech | GameTech companies focus on the technological enablement of the video game ecosystem (development, distribution, monetization, and competitive gaming), while explicitly excluding traditional online gambling activities (online poker and casino games) except those directly related to e-sports | 
| Games - Other | Other Games companies that don't currently fall into a defined sub-industry. | 

Additional sub-industries in this group:
+ Distribution/Platform Services
+ Lotteries
+ Simulation
+ User Engagement & Marketing
+ Work For Hire
+ eSports

### General Public Services
<a name="subind-general-public-services"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Economic Aid (Foreign or Domestic) | Governmental bodies that administer aid programs. | 
| Elections & Campaigns | Bodies that oversee, organize, or audit elections. Political parties that encourage political engagement through voting. | 
| Executive & Legislative Bodies | Bodies of elected or appointed groups that represent constituencies. The bodies serve broad government functions related to writing, enacting, executing, and enforcing laws and/or regulations (excludes police forces and military functions). | 
| Finance & Administration | Government agencies and other entities that support and deliver tax assessment and collection, accounting, auditing, budgeting, purchasing, custody of funds, administrative, and other activities. | 
| General Public Services - Other | Other General Public Services companies that don't currently fall into a defined sub-industry. Includes: Federal / Central Government - General Public Services and State & Local Government - General Public Services | 
| Health & Human Services | Government agencies and/or entities that support and deliver public health, healthcare delivery, and social and economic benefit programs to citizens. | 
| Independent Software Vendor - General Public Services | Technology customers where the majority of the business is targeted at serving Public Services entities. Includes: GovTech & FedTech | 
| Local Government | Entities that create and enforce local laws, manage services and activities which are adapted to the needs of the community they serve. The services that these councils provide include maintenance of roads and infrastructure, Provide water and waste management services, Manage development applications, town planning and licensing, Issue rates notices and infringements. | 
| State & Local Government Utilities | Government-owned and operated water supply, electric light and power, or gas supply. | 
| State Government | Governments that are higher in scope than local / municipal bodies, but lower in scope than federal / national bodies. | 
| System Integrator | Professional services companies focused on planning, design, implementation, and project management based on their government client's unique needs, often accelerating the government client's move to a cloud environment. | 
| Transportation Agencies & Authorities | State and local government agencies and/or entities that support and deliver infrastructure and activities related to (toll and non-toll) highways, streets, tunnels, bridges sidewalks, parking facilities, and ferries. Includes mass transit, including bus (non-school), commuter rail, light rail, or subway systems and terminals. | 

### Healthcare
<a name="subind-healthcare"></a>

Sub-industries:
+ HealthTech / Healthcare Independent Software Vendors (ISVs)
+ Healthcare Payers & Healthcare Agencies
+ Healthcare Providers

### Hi Tech, Electronics & Semiconductor
<a name="subind-hi-tech-electronics-semiconductor"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Consumer Electronics | Companies that make electronic devices such as mobile devices, televisions, audio equipment, computers, smartphones, and home security devices and offer related services, primarily supporting the consumer market. | 
| Electronic Manufacturing Services (EMS) | Electronic Manufacturing Services (EMS) includes Contract Manufacturers (CM) and Original Device Manufacturers (ODM). CMs produce goods and offer related services for another company's brand or label. An ODM is similar to a contract electronics manufacturer, but they typically own intellectual property (IP) for the product itself, while regular contract electronics manufacturers use their customers' designs and IP. | 
| Fabless Semiconductor | Fabless Semiconductor companies design, verify, and market semiconductor devices, but use third-party foundry services, and outsourced assembly and test (OSAT) services. The companies range in size from startups, to larger, globally distributed customers. | 
| Hi Tech & Electronics - Other | Other Hi Tech & Electronics companies that don't currently fall into a defined sub-industry. Companies may include Electronics Manufacturing Equipment Makers, Technical Support Services Companies, Electronics Distributors, and so on | 
| Integrated Semiconductor | Integrated Semiconductor companies design, verify, produce, test, and market semiconductor devices and related electronic components. The companies have substantial engineering and manufacturing operations and are geographically distributed. | 
| Original Equipment Manufacturers (OEM) | Original Equipment Manufacturers (OEM) includes Network Equipment Providers (NEP), Server & Storage System Makers, Hardcopy Peripheral (HCP) companies, and Test & Measure (T&M) companies. NEPs are companies that design, manufacture, and roll out products such as Mobile Systems, Fixed Networks, and related Services. Their customers are typically telcos and enterprises. Server & Storage System Makers are companies that make computer servers, storage systems, and related software. HCPs are companies that make electronics products like photocopiers and printers for corporations. T&M companies manufacture equipment used to test and measure electrical properties and signals, or manufacture test & measurement equipment that significantly leverage electronics components. | 
| Semiconductor Foundry & Packaging | Semiconductor Foundry and Packaging companies provide third-party foundry and related outsourced assembly and test (OSAT) services for fabless semiconductor companies. | 
| Semiconductors - Other | Other Semiconductor companies that don't currently fall into a defined sub-industry. Companies may include suppliers to the global semiconductor industry, including equipment manufacturers, Electronic Design Automation (EDA) software vendors, and providers of contract design services. | 

### Hospitality
<a name="subind-hospitality"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Hospitality & Leisure Related Services | Companies that provide activities, attractions, and services for leisure and hospitality, as well as providers of technology products and services for the hospitality industry, including for consumers (B2C) and operators (B2B). This includes member clubs, wellness, spas, fitness centers, gyms, health clubs, massage parlors, nail salons, and other leisure-related, hospitality-driven services and experiences. | 
| Hospitality - Other | Other Hospitality companies that don't currently fall into a defined sub-industry. | 

Additional sub-industries in this group:
+ Accommodation, Lodging, Casino, & Cruise

### Justice & Public Safety
<a name="subind-justice-public-safety"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Courts | Related to the judicial system | 
| Disaster Response | Large scale natural and man-made disaster mitigation | 
| Emergency Response | Law enforcement and medical emergency response | 
| Immigration | Cross border movements by non-citizens | 
| Justice & Public Safety - Other | Other Justice & Public Safety companies that don't currently fall into a defined sub-industry. | 
| Law Enforcement | Police activities and support | 
| Prisons | Management and support for the incarcerated. | 

### Life Sciences
<a name="subind-life-sciences"></a>

Sub-industries:
+ BioPharma & Biotech
+ Life Science Tech & Independent Software Vendors (ISVs)
+ Medical Devices

### Manufacturing
<a name="subind-manufacturing"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Cement & Materials | Companies that manufacture cement, concrete, bricks, aggregates, manufactured stone, Gypsum, and wallboard. Materials are used in commercial and residential applications. Excluded is Mining. | 
| Chemicals | Chemical, Specialty Chemical, and Petrochemical manufacturing companies produce industrial and residential chemicals. They convert raw materials (oil, natural gas, air, water, metals, and minerals) into more than 70,000 different products used in secondary manufacturing operations (like Consumer Packaged Goods [CPG] and Plastics), commercial such as acid, caustic, benzene, methane, and propane, and household products such as herbicides and fertilizer. Also included are agrochemicals, plastics, polymers, and rubber. Excluded are Pharmaceuticals and Nutraceuticals. | 
| Glass | The industry includes four segments: flat glass manufacturing, including laminated glass; pressed or blown glass and glassware; glass container manufacturing, including bottles and jars; and product manufacturing from purchased glass, which includes lighting, mirrors, architectural glass and electronic glassware. | 
| Industrial Manufacturing | Includes Appliance Manufacturing companies that make Consumer Appliances and have a Business to Consumer (B2C) process. | 
| Industrial Manufacturing - Machine, Fab, Tools | Establishments primarily engaged in manufacturing fabricated metal products (except forgings and stampings, cutlery and hand-tools, architectural and structural metals, boilers, tanks, shipping containers, hardware, spring and wire products, machine shop products, turned products, screws, nuts and bolts, metal valves, ball and roller bearings, ammunition, small arms and other ordnances and accessories, and fabricated pipes and pipe fittings). | 
| Manufacturing - Independent Software Vendors (ISVs) | Technology provider companies which develop, maintain and market solutions addressing needs throughout the manufacturing industry. | 
| Manufacturing - Other | Other Manufacturing companies that don't currently fall into a defined sub-industry. | 
| Metals | Companies which develop and manufacture Steel, Aluminum, and rare metals through smelting and refining. They then use rolling, drawing, and extruding operations to make sheet, strip, bar, rod, or wire, and in molten form to make castings and other basic metal products used in commercial structures, devices, appliances, vehicles, wire, tools, and so on Excluded is mining. | 
| Process Manufacturing | Process manufacturing is a production method in which goods are created by combining supplies, ingredients or raw materials using a predetermined formula or "recipe." The approach is frequently employed in industries where goods are produced in bulk using sequential steps that are performed in a certain order. | 
| Pulp & Paper | Fibrous wood raw material is used to produce wood products for building materials or pulp typically converted to paper. Pulp is converted into paper. Pulp making can be done mechanically or chemically. The pulp is then bleached and further processed, depending on the type and grade of paper that is to be produced into products such as printing paper, boxes, toilet paper, and many other paper products. Wood products are made from cutting raw wood into studs and boards along with particles used for plywood, particle board, and fiber board. | 
| Robotics & Drones | Companies in this vertical develop mechanical devices that are automated or remote controlled, including machinery that performs repetitive tasks for manufacturing, machinery that performs precise tasks for surgery or semiconductor production and uncrewed vehicles. | 
| Textiles | Textile manufacturing is based on the conversion of fiber into yarn then yarn into fabric. These are then dyed or printed and fabricated into clothes, linens, and carpeting. Different types of fibers are used to produce yarn such as cotton, polypropylene, wool, polyester, and nylon. | 

### Media & Entertainment
<a name="subind-media-entertainment"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Broadcast & Networks | Broadcast facilities involved in the linear playout of television programming. | 
| Direct to Consumer, Over-the-top (OTT), Media Devices | Providers of over-the-top streaming services for video content. | 
| Libraries & Museums | Digitization and curation of collections though digital media | 
| Media & Entertainment - Other | Other companies Media & Entertainment that don't currently fall into a defined sub-industry. | 
| Media ISV | Partners running on AWS that enable customers to run their workloads, above and beyond existing AWS services. | 
| Media Service Providers | Companies that specialize in post-production services including color correction, editing, sound, effects, mastering, finishing and localization. | 
| Music & Radio - Music Creator Tools & Distributors | Distributors: Services that distribute independent music to Digital Service Providers (DSPs) on behalf of artists. Creator Tools: stem and loop distributors, AI mixing and mastering, and AI content metadata generators. | 
| Music & Radio - Music Digital Service Providers (DSPs) & Whitelabel Operators | Subscription & ad-supported on-demand and non-interactive music streaming platforms and white-label providers of Digital Service Providers (DSPs)-like services. | 
| Music & Radio - Music Rights holders | Global owners and administrators of recorded music & publishing (composition) rights. Also, royalty-free music distributors for film, TV, video, social, and games. | 
| Music & Radio - Other | Music trade groups, content recognition providers, AI music generation services, realtime audio. | 
| Music & Radio - Podcast Services | Podcast production, distribution, and monetization platforms | 
| Music & Radio - Satellite & Terrestrial Radio | Broadcast radio networks and station operators | 
| Publishing - Data Print, Digital Business to Business (B2B) | Publishers with both print and digital propositions, but focused on Business to Business (B2B). | 
| Publishing - Digital Native Publisher | Publishers born in the cloud, including Media eCommerce – online marketplaces, very often owned by publishers. | 
| Publishing - Other | for example book publishers, publishing tech, press agencies | 
| Publishing - Print, Digital Direct to Consumer (D2C) | Publishers with both traditional print and digital propositions, incl. magazines, newspapers, and so on Their proposition goes directly to customer. | 
| Sports - Clubs & Teams | Organizations that run clubs & teams who need to attract the top athletes and sponsors, fan engagement is a top priority. | 
| Sports - Distributors | Sports distributors who buy media rights and monetize them to sports fans, normally broadcasters and over-the-top (OTT) platforms. | 
| Sports - Federations & Leagues | Organizations that govern and organize live sports events | 
| Sports - Other | Sports accounts that don't fit into other available sports categories, for example agencies, media rights, sponsors. | 
| Sports - Service Providers | Companies that provide ad hoc services to sports organizations, often own OB trucks or networks. | 
| Studios | Companies engaged in producing content for feature film, TV, shorts, commercials, and other. They are involved in operations surrounding rights acquisition, content preparation and distribution of video content to viewer venues (theatrical, TV, digital platforms, airlines). | 

Additional sub-industries in this group:
+ Live Events & Ticketing
+ Music & Radio - Music Performing Rights Organizations (PROs), Collection Societies, & Rights Administrators
+ Sports - Venues

### Mining & Minerals
<a name="subind-mining-minerals"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Industrial Minerals | Companies that are developing or operating a geological deposit for the production and delivery of industrial products (diamonds, limestone, cement, aggregates, concrete, bitumen, potash). | 
| Mining & Metals | Companies that are developing or operating an orebody deposit for the production and delivery of metals and fuels (gold, copper, nickel, zinc, iron, aluminum, uranium, coal). | 
| Mining & Minerals - Other | Other Mining & Minerals companies that don't currently fall into a defined sub-industry. | 

Additional sub-industries in this group:
+ Mining Equipment, Technology, & Services (METS)

### Professional Services
<a name="subind-professional-services"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Accounting | The system of recording and summarizing business and financial transactions and analyzing, verifying, and reporting the results. This includes both the firms, and software/technologies, that support these efforts. These firms and technologies offer and support services such as: Auditing, Tax Preparation and Planning, Bookkeeping, Payroll Processing and Advisory Services | 
| Design & Engineering | Boutique engineering firms, specialty design and engineering services. | 
| Legal | Legal services provided by legal professionals; can include corporate legal departments; federal, state and local governments; and criminal and civil courts. Includes: any online legal services (either Business to Business [B2B] or Business to Consumer [B2C]) as well as lawyer search providers to connect consumers to lawyers. Includes: E-discovery which refers to any process in which electronic data is searched and obtained for evident and other practice management software that provides billing, time, and contract management tools to law firms. Includes: Legal Marketplace, Legal Software and Digital Tools. | 
| Professional Services - Other | Other Professional Services companies that don't currently fall into a defined sub-industry. | 

Additional sub-industries in this group:
+ Consulting services/outsourcing
+ Customer care

### Restaurants & Food Tech
<a name="subind-restaurants-food-tech"></a>

Sub-industries:
+ Restaurants, Catering & Food Service

### Retail & Wholesale
<a name="subind-retail-wholesale"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Department Stores | A Department Store retailer comprises establishments that sell mainly fashion, apparel, and non-grocery items. Department Stores refers to a wide array of consumer products in different product categories known as "departments" commonly sold in retail stores. | 
| General Merchandise - Discount Stores | Discount stores: A Discount Store retailer comprises establishments that sell mainly non-grocery items at prices lower than those asked by traditional retail outlets. | 
| General Merchandise - Mass Merchandisers | Mass Merchandisers: comprises establishments that provide a one stop shop for all the groceries and provide multiple items like appliances, furniture, accessories, clothing and so on The mass merchandisers offer wide range of products in different categories and attract large number of customers on a daily basis. The idea behind mass merchandising is to get higher volumes at lower price. | 
| General Merchandise - Specialty Hardlines | Specialty Hardlines: Specialty hardlines establishments are retail businesses that focus on specific product categories either specializing on specific merchandise, such as toys, electronics, home/DIY, furniture, pet, sporting goods, auto, or on a target audience, such as contractors, sports enthusiasts, or audio enthusiasts. | 
| Grocery Drug & Convenience - Convenience & Energy | Small format retail stores (with and without fuel/EV sales) focusing on providing convenience-oriented product categories including snacks, fountain and packaged beverages, tobacco, beer and wine, key groceries, and often a variety of fresh, prepared and made-to-order food items. Also includes highway-oriented commercial truck stops that include retail and hospitality services. | 
| Grocery Drug & Convenience - Drug Stores & Pharmacy Retail | Retail stores focused on providing pharmacy services including prescriptions and health management; alongside over-the-counter medications, health and beauty products, greeting cards, as well as FMCG categories including food, snacks, and beverages. Also with customer services including photo processing and office/print services. | 
| Grocery Drug & Convenience - Grocery | Grocery: comprises establishments generally known as supermarkets and grocery stores, specialty food stores such as meat markets, fish & seafood markets, fruit & vegetable markets, baked goods, and beer/wine/liquor. Also can include large-scale superstores/supercenters/hypermarket formats where the primary SKUs are contained in fast moving consumer goods (FMCG) categories, including packaged and canned goods, fresh meats & produce, prepared foods, and health and beauty products. Also includes centralized grocery wholesalers (cooperatives) who support networks of independent grocery store operators | 
| Grocery Drug & Convenience - Warehouse & Clubs | Warehouse & Club: typically large-format, warehouse store formats with a membership-oriented customer base. Products include the full array of food and non-food categories, often sold in large or volume sized packaging. Will often include significant prepared foods and other member services including eye care and pharmacy. | 
| Merchant Wholesalers | Wholesalers sell merchandise to other businesses and normally operate from a warehouse or office. These warehouses and offices are characterized by having little or no display of merchandise. In addition, neither the design nor the location of the premises is intended to solicit walk-in traffic. Wholesalers do not normally use advertising directed to the general public. Customers are generally reached initially via telephone, in-person marketing, or by specialized advertising that may include Internet and other electronic means. | 
| Retail & Wholesale - Other | Other Retail & Wholesale companies that don't currently fall into a defined sub-industry. | 
| Retail Technology | Technology Suppliers are Independent Software Vendors (ISVs) and System Integrators (SIs) that cater predominately to the retail market. These companies provide technology solutions such as consumer insights, media analytics, demand planning, Direct to consumer and product research. | 
| eCommerce | E-commerce (electronic commerce) is the buying and selling of goods and services, or the transmitting of funds or data, over an electronic network, primarily the internet. These companies may have zero to minimal brick-and-mortar presence. They leverage the internet and digital technologies to reach a wider customer base, often on a national or global scale. Includes direct-to-consumer and marketplaces. | 

Additional sub-industries in this group:
+ Specialty Retail

### Social Services
<a name="subind-social-services"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Animals | Organizations that advocate for, provide services for, or provide other support for animals. Inc charities and memberships. | 
| Civil Rights | Organizations that advocate for, provide services for, or provide other support to individuals or groups whose civil rights are at risk / impinged. Includes: Charities and Memberships | 
| Community Housing | Organizations that advocate for, provide services for, or provide other support to individuals or groups in need of housing. Includes: Charities and Memberships | 
| Employment | Services designed to help individuals gain employment, or to increase employability. Includes: Charities and Memberships | 
| Faith | Churches and faith-based organizations. | 
| Family, Women & Children | Companies that advocate for, provide services for, or other support for families, women, and/or children. Includes: Charities and Memberships | 
| Nutrition | Organizations that advocate for, provide services for, or provide other support to individuals or groups in need of nutrition / food security. | 
| Research | Independent institutions that conduct scientific research across a number of disciplines in an effort to increase publications and advance the brand of the institution and science. | 
| Sickness Disability | Companies that advocate for, provide services for, or other support for persons with illnesses or disabilities. Includes: Charities and Memberships | 
| Social Protection - Other | Other Social Services companies that don't currently fall into a defined sub-industry. | 
| Survivors/Victim Support | Companies that advocate for, provide services for, or other support for survivors/victims of abuse, trauma, illness, or other events that negatively impact individuals, families, or groups. Includes: Charities and Memberships. | 

### Software & Internet
<a name="subind-software-internet"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Artificial Intelligence (AI)/Machine Learning (ML) | Artificial intelligence (AI) focuses on creating intelligent computers that can perceive their environment and make decisions to maximize the chances of reaching their goals. AI/ML applications include NLP, speech recognition, computer vision, robotic control and accelerating processes in the empirical sciences. Artificial intelligence and Machine Learning programs are concerned with the development and study of statistical algorithms that can learn from data and generalize to unseen data, and thus perform tasks without explicit instructions | 
| Augmented Reality (AR)/Virtual Reality (VR) | Augmented reality (AR) technologies superimpose computer-generated images over a users' view of the real world to alter or enhance their perception of reality. Companies in this vertical develop hardware and software, create content and/or distribute AR-related products. Virtual reality (VR) companies develop software and hardware that immerse users in a three-dimensional, virtual world. Virtual worlds are created using wearable devices, such as head-mounted stereoptical displays or gloves with embedded sensors. Virtual reality also includes environments where users can interact with each other through computer-generated avatars. | 
| Business Intelligence & Data Analytics | Companies focused on the communication and analysis of data, including data integration, data mining, data visualization, business intelligence, and data analytics. | 
| Communication & Collaboration | Tools designed to facilitate remote work, improve business productivity, connect workforces to each other. Includes virtual office, video conferencing, documentation & knowledge, project management, team analytics, collaborative design, productivity & workspace, and messaging & chat. | 
| Computer Vision | Computer vision is the subcategory of artificial intelligence that focuses on building and using digital systems to process, analyze and interpret visual data. The goal of computer vision is to enable computing devices to correctly identify an object or person in a digital image and take appropriate action. | 
| Decentralized Finance | Decentralized finance offers financial instruments without relying on intermediaries such as brokerages, exchanges, or banks by using smart contracts on a blockchain | 
| DevOps | The DevOps vertical encompasses companies that help organizations develop, operationalize and monitor software and applications at scale. Segments within this vertical include building and testing tools and deployment and runtime tools. | 
| Generative AI | Generative artificial intelligence is artificial intelligence capable of generating text, images, videos, or other data using generative models, often in response to prompts. Generative AI models learn the patterns and structure of their input training data and then generate new data that has similar characteristics | 
| Internet Infrastructure | Companies providing tools foundational to creating end applications that allow IT to be used and consumed more efficiently. | 
| Internet of Things (IoT) | Internet of Things (IoT) companies provide products enabled with sensors and actuators embedded in physical objects and/or software that uses this sensor data to improve the user-experience or allows for sharing this data with a network of other devices. | 
| Mapping | Mapping companies provide mapping data and related geospatial content/analytics to customers interested in mapping content, navigation services, and location analyses. Includes: Location-Based Services and Navigation Services | 
| Natural Language Processing | Natural Language Processing (NLP) falls under the fields of computer science, linguistics, and artificial intelligence. NLP deals with how computers understand, process, and manipulate human languages. It can involve things like interpreting the semantic meaning of language, translating between human languages, or recognizing patterns in human languages. It makes use of statistical methods, machine learning, neural networks and text mining. | 
| Networking | Companies providing tools or solutions to connect computers using network technology. | 
| Quantum | Technology products and services that leverage or are powered by quantum computing and mechanics. This encompasses building and installing quantum computing systems for customers to quantum powered information security products. | 
| Security & Monitoring | Security companies develop security software applications and provide cloud-based analytics services focused on driving security insights to users. Monitoring companies deliver tools and services enabling developers and operations teams' visibility to their full infrastructure - cloud, servers, apps, services, metrics, and more – all in one place. Includes cybersecurity and network security companies. | 
| Software | Companies providing application software, system software including operating systems and device drivers, middleware, embedded software, software programming tools, and libraries. | 
| Software & Internet - Other | Other Software & Internet companies that don't currently fall into a defined sub-industry. | 
| Storage | Companies providing tools or solutions to store data in a secure and retrievable manner. Includes: Database - tools to support storage and access of data | 
| Web3 Applications | Web3 includes companies working in the spaces characterized by decentralized ownership and control of digital spaces. Includes blockchain-native applications. Includes Non-Fungible Tokens (NFTs), Metaverse, GameFi, and Web3 Infrastructure/Dev Tools spaces. | 

### Telecommunications
<a name="subind-telecommunications"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Communications Service Provider (CSP) Carrier - Cloud Challenger, Mobile Virtual Network Operator (MVNO), Mobile Virtual Network Enabler (MVNE) | Communications Service Provider (CSP) belonging to First-mover, Challenger, or Cloud-focused Disruptor group, has a culture of innovation and moving fast to adopt new standards, to implement fundamental change to core system, to delivery new services to the industry, or to adopt a cloud-first strategy. They include cable operators transitioning to network providers and Mobile Virtual Network Operator (MVNO) / Mobile Virtual Network Enabler (MVNE). | 
| Communications Service Provider (CSP) Carrier - Infrastructure | Operates physical facilities (for example cell towers, data centers) but does not primarily provide network services. | 
| Communications Service Provider (CSP) Carrier - Network | Provides network and broadband infrastructure but does not offer retail or wholesale telecom services, including Internet Service Provider (ISP), metro-Ethernet (Metro-E), land or submarine fiber network, mobile backhaul network), and so on | 
| Communications Service Provider (CSP) Carrier - Telecom | Facilities-based communications service provider (that is provides services over a network they operate), including fixed line, wireless, mobile, cable / multiple-system operator (MSO), and so on | 
| Communications Service Provider Communications as a Service (CSP CaaS) | Cloud-based communications service provider, including Unified Communications as a Service (UCaaS), Contact Center as a Service (CCaaS), Communications Platform as a Service (CPaaS), Audio & Video Conferencing, and so on | 
| Supplier, End-user side | Provider of devices or software deployed at the end-user site; includes Enterprise & Consumer (handsets, set-top box, customer-premise router, on-premise Private Branch EXchange [PBX], and so on). | 
| Supplier, Provider side - ISV | Provider of telecom software-based services that is deployed within the Communications Service Provider (CSP) platform. | 
| Supplier, Provider side - Network Equipment Provider (NEP) | Provider of telecom network equipment (hardware-based; but likely also software-based) that is deployed within a Communications Service Provider (CSP) platform. | 
| Telecom System Integrators (SIs), Managed Service Provider (MSP), Consultant | Systems integrators, managed service providers, and consulting firms that have practice areas focused on Communications Service Providers (CSPs). Note: Most of the Network Equipment Provider (NEP) & Independent Software Vendors (ISVs) telecom technology suppliers offer professional services (for example , System Integrators [SIs] & Manager Service Providers [MSP]) for their own products; and some have robust practices that also include offering support for products from multiple other vendors. | 
| Telecommunications - Other | Everything else that does not fit above and not large enough opportunity to create a separate category. | 

### Transportation & Logistics
<a name="subind-transportation-logistics"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Logistics Service Providers (LSP) | Providers of services both physical and non-physical (that is technology) to assist in the movement of goods, including warehousing, freight forwarding, parcel, and post. | 
| Maritime | The movement of goods over water including shipping, ports and marine. | 
| Postal | This industry comprises establishments primarily engaged in providing mail services under a universal service obligation; arranging transportation of freight between shippers and carriers. | 
| Rail / Intermodal | The movement of goods over the railway tracks both public and private including intermodal. | 
| Transportation & Logistics - Other | Other Transportation & Logistics companies that don't currently fall into a defined sub-industry. | 
| Transportation & Logistics Independent Software Vendors (ISVs) | Develops and sells software products tailored to the Transportation & Logistics (T&L) industry to assist in the planning and execution of the movement of goods. Includes: Fleet Management & Logistics - Organizational and administrative approach for companies to coordinate work vehicles to reduce inefficiencies and costs. | 
| Trucking | The movement of goods by road including Full Truck Load (FTL) and Less Than Truckload (LTL). | 
| Warehousing & Distribution | This industry comprises establishments primarily engaged in operating merchandise warehousing and storage facilities. These establishments generally handle goods in containers, such as boxes, barrels, and/or drums, using equipment, such as forklifts, pallets, and racks. | 

### Travel
<a name="subind-travel"></a>


| **Sub-Industry** | **Definition** | 
| --- | --- | 
| Airports | Companies involved in operating or servicing places with a complex of runways and buildings for the take-off, landing, and maintenance of aircraft, with facilities for passengers, cargo, and flight management. | 
| Ground Transportation | Businesses that operate or provides services to companies that provide transportation of people over land or water, including micro-mobility/ride hailing, passenger rail (regular scheduled non-urban passenger transportation over rail), car rental (automobile rentals for short periods of time to the public, generally ranging from a few hours to a few weeks), bus operators (scheduled, non-commute bus services) and ferry. This excludes providers of public commuter traffic such as transit systems. | 
| Travel - Other | Other Travel companies that don't currently fall into a defined sub-industry. | 
| Travel Related Services | B2B and ISV companies serving the travel industry providing innovative software and solutions that optimize operations, enhance customer experience, and drive business growth for airlines, airports, travel sellers, and ground transportation companies. These companies address critical areas such as flight operations, aviation training, baggage management, ground handling agents, private jet brokers, private jet management, passenger experience, revenue management, analytics and reporting, distribution, and ground transportation management. Their cutting-edge solutions enable informed decision-making, operations continuity, continuous improvement, and sustainable growth for the travel industry. | 
| Travel Sellers | Companies that facilitate the sales and distribution of travel products and services to end travelers (B2C). These companies operate online services like online travel agencies (OTAs) or travel websites. They may also offer offline services, such as travel agent kiosks at airports or retail stores. They generate revenue by charging consumers for their services, either through commissions from travel suppliers or through direct bookings. This is divided into 1) travel agencies, 2) tour operators, 3) consolidators, and 4) visitor information centers. These includes Online Travel Agents (OTA), Meta Search Engines (META), Travel Management Companies (TMC), Tour Operators/Travel Retailers (TA), Online/Self Booking Tools (OBT), and Others (for example Destination Management Companies, Specialty Travel). | 

Additional sub-industries in this group:
+ Passenger Airlines

### PS - Aerospace & Satellite
<a name="subind-ps-aerospace-satellite"></a>

Sub-industries:
+ PS - A&Stech
+ PS - Aerospace, Aviation, and Infrastructure
+ PS - Earth Observation
+ PS - GEO/MEO Satellite Service Operator
+ PS - Geospatial Analysis
+ PS - Human Space Flight/Exploration
+ PS - LEO (Telco, 5G, IoT) Constellation
+ PS - Launch & Propulsion
+ PS - Space Situational Awareness
+ PS - System Integrator/Consulting

### PS - Education
<a name="subind-ps-education"></a>

Sub-industries:
+ PS - Academic Medical Center and Research
+ PS - EdTech
+ PS - Government Owned Education Bodies
+ PS - Higher Education
+ PS - K-12
+ PS - Research Institutes

### PS - Federal/Central Govt
<a name="subind-ps-federal-central-govt"></a>

Sub-industries:
+ PS - Defense
+ PS - FedTech
+ PS - Financial Services
+ PS - General Public Services
+ PS - Government Linked Companies
+ PS - Health Services
+ PS - Justice and Public Safety
+ PS - Lottery
+ PS - Media
+ PS - National Security
+ PS - Postal
+ PS - Transportation Agencies and Authorities
+ PS - Utilities

### PS - Healthcare
<a name="subind-ps-healthcare"></a>

Sub-industries:
+ PS - Ambulatory and Primary Care
+ PS - Diagnostics
+ PS - HealthTech
+ PS - Healthcare Agencies
+ PS - Healthcare Payers or Insurers
+ PS - Hospital and Hospital Networks
+ PS - Pharmacy
+ PS - Social Care

### PS - Multi-Industry Indirect Channel
<a name="subind-ps-multi-industry-indirect-channel"></a>

Sub-industries:
+ PS - Distributor
+ PS - Reseller
+ PS - Technology Services

### PS - Non-Profit Organization
<a name="subind-ps-non-profit-organization"></a>

Sub-industries:
+ PS - Charities
+ PS - Credit Unions
+ PS - Housing
+ PS - Membership
+ PS - NPOTech
+ PS - Research

### PS - State and Local Govt
<a name="subind-ps-state-and-local-govt"></a>

Sub-industries:
+ PS - GovTech
+ PS - Labor & Workforce
+ PS - Local Government Authority
+ PS - Social & Human Services