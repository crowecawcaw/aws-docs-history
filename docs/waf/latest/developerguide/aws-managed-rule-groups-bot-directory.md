

**Introducing a new console experience for AWS WAF**

You can now use the updated experience to access AWS WAF functionality anywhere in the console. For more details, see [Working with the console](https://docs.aws.amazon.com/waf/latest/developerguide/working-with-console.html). 

# Bot Control bot directory

This directory lists the bots that the Bot Control managed rule group recognizes, in two tables. The first table lists the bots that the latest version of the rule group recognizes by their signatures, with the first version that recognizes each bot. Earlier versions recognize fewer bots, so if a label is missing from your requests, compare the bot's version with the version that your web ACL uses. The second table lists the bots that the rule group verifies through Web Bot Authentication (WBA). AWS adds and removes WBA bots independently of rule group versions, so that table shows the date it was last updated. For each bot, both tables show the labels that the rule group adds and whether it verifies the bot. The columns are described in [Column descriptions](#aws-managed-rule-groups-bot-directory-columns), after the tables. 

Every label has the prefix `awswaf:managed:aws:bot-control:`. For example, the rule group adds these labels to requests from `gptbot`: 
+ `awswaf:managed:aws:bot-control:bot:name:gptbot`
+ `awswaf:managed:aws:bot-control:bot:category:ai`
+ `awswaf:managed:aws:bot-control:bot:organization:openai`
+ `awswaf:managed:aws:bot-control:bot:intent:train_ai`

## Bots recognized by signature
<a name="aws-managed-rule-groups-bot-directory-signature"></a>

The following table lists the bots that the latest version of the rule group recognizes by their signatures, grouped by category. 


| \# | Category | Bot | Organization | Intent | Verification | Since version | 
| --- | --- | --- | --- | --- | --- | --- | 
| 1 | advertising, search\_engine | adidxbot | microsoft | – | Verified | 1.0 | 
| 2 | advertising | admantx | – | – | Unverified | 1.0 | 
| 3 | advertising | adstxtcrawler | – | – | Unverified | 5.0 | 
| 4 | advertising | ahrefsbot | ahrefs | – | Verified | 1.0 | 
| 5 | advertising | amazon\_adbot | amazon | – | Verified | 1.0 | 
| 6 | advertising | amazon\_advertising\_ad\_standards\_bot | amazon | – | Unverified | 7.0 | 
| 7 | advertising | amazon\_contxtbot | – | – | Unverified | 5.0 | 
| 8 | advertising | assaybot | indexexchange | – | Unverified | 7.0 | 
| 9 | advertising | audigentadbot | – | – | Unverified | 6.1 | 
| 10 | advertising | bigupdatabot | – | – | Unverified | 5.0 | 
| 11 | advertising | brightedgebot | – | – | Unverified | 5.0 | 
| 12 | advertising | channable\_importer | – | – | Unverified | 5.0 | 
| 13 | advertising | contextualbot | – | – | Unverified | 6.1 | 
| 14 | advertising | criteobot | criteo | – | Unverified | 1.0 | 
| 15 | advertising | doubleverify | – | – | Unverified | 5.0 | 
| 16 | advertising | email\_marketing\_high\_priority | – | – | Unverified | 5.0 | 
| 17 | advertising | email\_marketing\_low\_priority | – | – | Unverified | 5.0 | 
| 18 | advertising | feedfinder | – | – | Unverified | 1.0 | 
| 19 | advertising | getintent | – | – | Unverified | 1.0 | 
| 20 | advertising | google\_adsbot | google | – | Verified | 1.0 | 
| 21 | advertising | google\_adsense | google | – | Verified | 1.0 | 
| 22 | advertising | google\_mediapartners | google | – | Verified | 1.0 | 
| 23 | advertising | grapeshot | oracle | – | Unverified | 1.0 | 
| 24 | advertising | groovinads | – | – | Unverified | 5.0 | 
| 25 | advertising | ias\_crawler | – | – | Unverified | 5.0 | 
| 26 | advertising | klaviyo | – | – | Unverified | 5.0 | 
| 27 | advertising | magpie | brandwatch | – | Unverified | 1.0 | 
| 28 | advertising | mediavine\_metadata\_parser | – | – | Unverified | 5.0 | 
| 29 | advertising | meta-externalads | facebook | – | Verified | 3.3 | 
| 30 | advertising | mgidbot | – | – | Unverified | 5.0 | 
| 31 | advertising | microadbot | microad | – | Unverified | 7.0 | 
| 32 | advertising | missinglettrbot | – | – | Unverified | 5.0 | 
| 33 | advertising | moatbot | oracle | – | Unverified | 1.0 | 
| 34 | advertising | moodlebot | – | – | Unverified | 1.0 | 
| 35 | advertising | naver\_ads | naver | – | Verified | 2.0 | 
| 36 | advertising | noorobot | – | – | Unverified | 5.0 | 
| 37 | advertising | oai\_adsbot | openai | – | Verified | 6.0 | 
| 38 | advertising | outbrain | – | – | Unverified | 5.0 | 
| 39 | advertising | peer39 | – | – | Unverified | 6.1 | 
| 40 | advertising | proximic | comscore | – | Unverified | 1.0 | 
| 41 | advertising | pulsepoint | – | – | Unverified | 6.1 | 
| 42 | advertising | quantcastbot | quantcast | – | Verified | 5.0 | 
| 43 | advertising | qwantify | qwant | – | Unverified | 1.0 | 
| 44 | advertising | reelevant | – | – | Unverified | 5.0 | 
| 45 | advertising | salesforce | – | – | Unverified | 5.0 | 
| 46 | advertising | salesviewer | – | – | Unverified | 5.0 | 
| 47 | advertising | slickstream | raptive | – | Verified | 5.0 | 
| 48 | advertising | smartologybot | – | – | Unverified | 5.0 | 
| 49 | advertising | snapchatads | snap | – | Unverified | 6.1 | 
| 50 | advertising | superfeedr | – | – | Unverified | 1.0 | 
| 51 | advertising | taboolabot | taboola | – | Unverified | 1.0 | 
| 52 | advertising | ttd\_content | the\_trade\_desk | – | Verified | 5.0 | 
| 53 | advertising | verity | gumgum | – | Unverified | 6.1 | 
| 54 | advertising | yahoo\_japan | – | – | Unverified | 5.0 | 
| 55 | advertising | yahooadmonitor | – | – | Unverified | 5.0 | 
| 56 | advertising | yextbot | yext | – | Verified | 5.0 | 
| 57 | ai | accoona | – | train\_ai | Unverified | 5.0 | 
| 58 | ai | amazon\_kendra | – | train\_ai | Unverified | 5.0 | 
| 59 | ai | amazon\_qbusiness | amazon | – | Unverified | 6.1 | 
| 60 | ai | amzn\_user | amazon | – | Verified | 6.1 | 
| 61 | ai | anthropic | anthropic | train\_ai | Verified | 2.0 | 
| 62 | ai | applebot\_extended | apple | train\_ai | Unverified | 2.0 | 
| 63 | ai | awario | – | train\_ai | Unverified | 5.0 | 
| 64 | ai | azureai\_searchbot | microsoft | – | Unverified | 6.1 | 
| 65 | ai | bedrockbot | amazon | ai\_assistant | Verified | 2.0 | 
| 66 | ai | big\_sur\_ai | – | train\_ai | Unverified | 5.0 | 
| 67 | ai, seo | bytespider | bytedance | train\_ai | Verified | 1.0 | 
| 68 | ai | chatglm\_spider | – | train\_ai | Unverified | 7.0 | 
| 69 | ai | chatgpt | openai | ai\_assistant | Unverified | 1.0 | 
| 70 | ai | chatgpt\_user | openai | ai\_assistant | User triggered | 1.0 | 
| 71 | ai | claude\_searchbot | anthropic | search | Verified | 6.1 | 
| 72 | ai | claude\_user | anthropic | ai\_assistant | Verified | 4.1 | 
| 73 | ai | claude\_web | anthropic | ai\_assistant | Verified | 4.1 | 
| 74 | ai | claudebot | anthropic | ai\_assistant, train\_ai | Verified | 2.0 | 
| 75 | ai | cohere | – | ai\_assistant | Unverified | 2.0 | 
| 76 | ai | cotoyogi | rois | train\_ai | Verified | 5.0 | 
| 77 | ai | datenbank | – | train\_ai | Unverified | 5.0 | 
| 78 | ai | deepseekbot | – | train\_ai | Unverified | 7.0 | 
| 79 | ai | devin | cognition | ai\_assistant | Verified | 5.0 | 
| 80 | ai | diffbot | – | train\_ai | Unverified | 2.0 | 
| 81 | ai | duckassistbot | duckduckgo | ai\_assistant | Verified | 3.3 | 
| 82 | ai | elevenlabsbot | – | – | Unverified | 6.1 | 
| 83 | ai | exabot | exa | search | Unverified | 6.1 | 
| 84 | ai | facebook\_bot | facebook | train\_ai | Verified | 1.0 | 
| 85 | ai | factset\_spyderbot | – | train\_ai | Unverified | 5.0 | 
| 86 | ai | flyriverbot | – | – | Unverified | 6.1 | 
| 87 | ai | gemini\_deep\_research | google | ai\_assistant | Verified | 3.3 | 
| 88 | ai | gensparkbot | – | – | Unverified | 6.1 | 
| 89 | ai | google\_extended | – | train\_ai | Unverified | 7.0 | 
| 90 | ai | gptbot | openai | train\_ai | Verified | 1.0 | 
| 91 | ai | grokbot | – | ai\_assistant | Unverified | 7.0 | 
| 92 | ai | kimebot | – | – | Unverified | 6.1 | 
| 93 | ai | kimi\_searchbot | – | search | Unverified | 7.0 | 
| 94 | ai | kimibot | – | train\_ai | Unverified | 7.0 | 
| 95 | ai | marfeel | marfeel | content\_optimization | Verified | 1.0 | 
| 96 | ai | meta-webindexer | facebook | search | Verified | 3.3 | 
| 97 | ai | metaexternalagent | facebook | train\_ai | Verified | 2.0 | 
| 98 | ai | mistralai\_user | – | ai\_assistant | Unverified | 5.0 | 
| 99 | ai | moonshotbot | – | train\_ai | Unverified | 7.0 | 
| 100 | ai | nova\_act | – | ai\_assistant | Unverified | 3.2 | 
| 101 | ai | omgili | – | train\_ai | Unverified | 2.0 | 
| 102 | ai | perplexity-user | perplexity | ai\_assistant | Verified | 3.3 | 
| 103 | ai | perplexity\_research\_bot | perplexity | search | Unverified | 6.1 | 
| 104 | ai | perplexitybot | perplexity | search | Verified | 2.0 | 
| 105 | ai | qualifiedbot | qualified | train\_ai | Verified | 5.0 | 
| 106 | ai | qwenbot | – | train\_ai | Unverified | 7.0 | 
| 107 | ai | reflectionbot | reflection\_ai | train\_ai | Verified | 7.0 | 
| 108 | ai | searchbot | openai | search | Verified | 3.2 | 
| 109 | ai | shapbot | parallel\_ai | search | Verified | 6.1 | 
| 110 | ai | tawktobot | – | – | Unverified | 6.1 | 
| 111 | ai | timpibot | – | search | Unverified | 2.0 | 
| 112 | ai | wardbot | ward | train\_ai | Verified | 5.0 | 
| 113 | ai | yibot | – | train\_ai | Unverified | 7.0 | 
| 114 | ai | youbot | you\_com | search | Verified | 6.1 | 
| 115 | archiver | ccbot | common\_crawl | – | Verified | 1.0 | 
| 116 | archiver | heritrix | – | – | Unverified | 1.0 | 
| 117 | archiver | internet\_archive | – | – | Unverified | 1.0 | 
| 118 | archiver | xy\_archive\_compliance\_bot | xy\_planning\_network | – | Verified | 5.0 | 
| 119 | content\_fetcher | aasa\_bot | apple | – | Unverified | 1.0 | 
| 120 | content\_fetcher | abcdatos | – | – | Unverified | 5.0 | 
| 121 | content\_fetcher | amazon\_product\_discovery | amazon | – | Verified | 5.0 | 
| 122 | content\_fetcher | applenewsbot | apple | – | Verified | 6.0 | 
| 123 | content\_fetcher | artemis\_web\_reader | capjamesg | – | Verified | 5.0 | 
| 124 | content\_fetcher | bazqux | – | – | Unverified | 5.0 | 
| 125 | content\_fetcher | bdfetch | – | – | Unverified | 5.0 | 
| 126 | content\_fetcher | bestchange\_bot | – | – | Unverified | 5.0 | 
| 127 | content\_fetcher | blinkx | – | – | Unverified | 5.0 | 
| 128 | content\_fetcher | blogtrottr | blogtrottr | – | Verified | 5.0 | 
| 129 | content\_fetcher | boardgameprices\_bot | – | – | Unverified | 5.0 | 
| 130 | content\_fetcher | buttondown\_rss\_feed\_parser | buttondown | – | Verified | 5.0 | 
| 131 | content\_fetcher | capitalonebot | – | – | Unverified | 5.0 | 
| 132 | content\_fetcher | censys | censys | – | Verified | 2.0 | 
| 133 | content\_fetcher | chrome\_lighthouse | google | – | Unverified | 1.0 | 
| 134 | content\_fetcher | convermaxbot | – | – | Unverified | 5.0 | 
| 135 | content\_fetcher | cozi\_icalendar | – | – | Unverified | 5.0 | 
| 136 | content\_fetcher | embedly | – | – | Unverified | 1.0 | 
| 137 | content\_fetcher | emoneybot | – | – | Unverified | 5.0 | 
| 138 | content\_fetcher | epivoz\_crawler | – | – | Unverified | 5.0 | 
| 139 | content\_fetcher | exabot\_thumbnails | – | – | Unverified | 5.0 | 
| 140 | content\_fetcher | fedreporter\_bot\_for\_ffiec | – | – | Unverified | 5.0 | 
| 141 | content\_fetcher | feedbin | feedbin | – | Verified | 5.0 | 
| 142 | content\_fetcher | feeder | – | – | Unverified | 5.0 | 
| 143 | content\_fetcher | feedly | – | – | Unverified | 5.0 | 
| 144 | content\_fetcher | feedparser | – | – | Unverified | 6.1 | 
| 145 | content\_fetcher | feedspot | – | – | Unverified | 1.0 | 
| 146 | content\_fetcher | feedwind | – | – | Unverified | 5.0 | 
| 147 | content\_fetcher | fetch | – | – | Unverified | 5.0 | 
| 148 | content\_fetcher | findlinks | – | – | Unverified | 1.0 | 
| 149 | content\_fetcher | flipboard | flipboard | – | Verified | 1.0 | 
| 150 | content\_fetcher | genieo | – | – | Unverified | 1.0 | 
| 151 | content\_fetcher | google\_association\_service | google | – | Verified | 1.0 | 
| 152 | content\_fetcher | google\_cloud\_vertex\_bot | google | – | Verified | 3.2 | 
| 153 | content\_fetcher | google\_feedfetcher | google | – | Verified | 1.0 | 
| 154 | content\_fetcher | google\_inspection\_tool | google | – | Verified | 1.0 | 
| 155 | content\_fetcher | google\_lighthouse | google | – | Verified | 1.0 | 
| 156 | content\_fetcher | google\_publisher\_center | google | – | Verified | 1.0 | 
| 157 | content\_fetcher | google\_read\_aloud | google | – | Verified | 1.0 | 
| 158 | content\_fetcher | google\_site\_verification | google | – | User triggered | 1.0 | 
| 159 | content\_fetcher | googleweblight | google | – | Unverified | 1.0 | 
| 160 | content\_fetcher | gulperbot | – | – | Unverified | 5.0 | 
| 161 | content\_fetcher | hubspot\_feed\_fetcher | hubspot | – | Verified | 5.0 | 
| 162 | content\_fetcher | iframely | – | – | User triggered | 1.0 | 
| 163 | content\_fetcher | ifttt\_rss\_feed\_service | – | – | Unverified | 5.0 | 
| 164 | content\_fetcher | imagesift | – | – | Unverified | 2.0 | 
| 165 | content\_fetcher | imessage\_preview | apple | – | Unverified | 2.0 | 
| 166 | content\_fetcher | innguma\_fetcher | – | – | Unverified | 5.0 | 
| 167 | content\_fetcher | innologica | – | – | Unverified | 5.0 | 
| 168 | content\_fetcher | linksmanager | – | – | Unverified | 5.0 | 
| 169 | content\_fetcher | linkup | – | – | Unverified | 1.0 | 
| 170 | content\_fetcher | livedoor\_feedfetcher | – | – | Unverified | 5.0 | 
| 171 | content\_fetcher | livelapbot | – | – | Unverified | 1.0 | 
| 172 | content\_fetcher | magnetmebot | magnetme | – | Verified | 5.0 | 
| 173 | content\_fetcher | media\_monitoring\_bot | mediamonitoringbot | – | Verified | 5.0 | 
| 174 | content\_fetcher | meta-externalfetcher | facebook | – | Verified | 3.3 | 
| 175 | content\_fetcher | metauri | – | – | Unverified | 5.0 | 
| 176 | content\_fetcher | mirrorwebcrawler | – | – | Unverified | 5.0 | 
| 177 | content\_fetcher | mixrankbot | – | – | Unverified | 1.0 | 
| 178 | content\_fetcher | monitorss | – | – | Unverified | 5.0 | 
| 179 | content\_fetcher | motominerbot | motominer | – | Verified | 5.0 | 
| 180 | content\_fetcher | naver\_preview | naver | – | Verified | 1.0 | 
| 181 | content\_fetcher | netvibes | – | – | Unverified | 1.0 | 
| 182 | content\_fetcher | news\_blur | newsblur | – | Verified | 5.0 | 
| 183 | content\_fetcher | nooshub | – | – | Unverified | 5.0 | 
| 184 | content\_fetcher | nytimes | nytimes | – | Verified | 3.1 | 
| 185 | content\_fetcher | openrss | – | – | Unverified | 5.0 | 
| 186 | content\_fetcher | overcast | – | – | Unverified | 5.0 | 
| 187 | content\_fetcher | paperlibot | – | – | Unverified | 1.0 | 
| 188 | content\_fetcher | pocket | mozilla | – | Unverified | 1.0 | 
| 189 | content\_fetcher | pocketcasts\_feed\_parser | – | – | Unverified | 5.0 | 
| 190 | content\_fetcher | protopage | – | – | Unverified | 5.0 | 
| 191 | content\_fetcher | qwantbot | qwant | – | Verified | 6.0 | 
| 192 | content\_fetcher | rss2tg\_bot | – | – | Unverified | 5.0 | 
| 193 | content\_fetcher | rssapi | – | – | Unverified | 5.0 | 
| 194 | content\_fetcher | sae | – | – | Unverified | 5.0 | 
| 195 | content\_fetcher | scour\_rss\_bot | – | – | Unverified | 5.0 | 
| 196 | content\_fetcher | siriusxm | – | – | Unverified | 6.1 | 
| 197 | content\_fetcher | skroutzbot | skroutz | – | Verified | 5.0 | 
| 198 | content\_fetcher | statabot | – | – | Unverified | 5.0 | 
| 199 | content\_fetcher | statsdronebot | – | – | Unverified | 5.0 | 
| 200 | content\_fetcher | tickaroo\_content\_fetcher | tickaroo | – | User triggered | 7.0 | 
| 201 | content\_fetcher | tiktokspider | bytedance | – | Unverified | 7.0 | 
| 202 | content\_fetcher | unwindfetchor | – | – | Unverified | 5.0 | 
| 203 | content\_fetcher | upday | – | – | Unverified | 5.0 | 
| 204 | content\_fetcher | videootvbot | – | – | Unverified | 5.0 | 
| 205 | content\_fetcher | w3c\_validation\_services | w3c | – | Verified | 1.0 | 
| 206 | content\_fetcher | web\_copier | – | – | Unverified | 1.0 | 
| 207 | content\_fetcher | web\_spider\_mount | – | – | Unverified | 5.0 | 
| 208 | content\_fetcher | webtrends | – | – | Unverified | 5.0 | 
| 209 | content\_fetcher | xenulinksleuth | – | – | Unverified | 5.0 | 
| 210 | email\_client | outlook | microsoft | – | Unverified | 1.0 | 
| 211 | email\_client | yahoo\_mail | yahoo | – | Unverified | 1.0 | 
| 212 | http\_library | android\_programmatic\_http\_client | – | – | Unverified | 5.0 | 
| 213 | http\_library | apache | – | – | Unverified | 1.0 | 
| 214 | http\_library | axios | – | – | Unverified | 1.0 | 
| 215 | http\_library | camelhttpstream | – | – | Unverified | 5.0 | 
| 216 | http\_library | curl | – | – | Unverified | 1.0 | 
| 217 | http\_library | drupal | – | – | Unverified | 1.0 | 
| 218 | http\_library | eventmachine | – | – | Unverified | 5.0 | 
| 219 | http\_library | fake\_ie60\_java | – | – | Unverified | 5.0 | 
| 220 | http\_library | fasthttp | – | – | Unverified | 2.0 | 
| 221 | http\_library | go\_http | – | – | Unverified | 1.0 | 
| 222 | http\_library | guzzle | – | – | Unverified | 1.0 | 
| 223 | http\_library | hiongun | – | – | Unverified | 5.0 | 
| 224 | http\_library | httplite | – | – | Unverified | 5.0 | 
| 225 | http\_library | httprequester | – | – | Unverified | 5.0 | 
| 226 | http\_library | ipworks | – | – | Unverified | 5.0 | 
| 227 | http\_library | jakarta | – | – | Unverified | 1.0 | 
| 228 | http\_library | java | – | – | Unverified | 1.0 | 
| 229 | http\_library | javahttpclient | – | – | Unverified | 5.0 | 
| 230 | http\_library | jersey | – | – | Unverified | 1.0 | 
| 231 | http\_library | libhttp | – | – | Unverified | 1.0 | 
| 232 | http\_library | libperl | – | – | Unverified | 1.0 | 
| 233 | http\_library | livedoor | – | – | Unverified | 5.0 | 
| 234 | http\_library | node\_fetch | – | – | Unverified | 1.0 | 
| 235 | http\_library | nokia\_jumpbot\_mobile | – | – | Unverified | 5.0 | 
| 236 | http\_library | okhttp | – | – | Unverified | 1.0 | 
| 237 | http\_library | pear\_php | – | – | Unverified | 5.0 | 
| 238 | http\_library | poe | – | – | Unverified | 5.0 | 
| 239 | http\_library | pwabuilder | – | – | Unverified | 5.0 | 
| 240 | http\_library | python | – | – | Unverified | 1.0 | 
| 241 | http\_library | python\_requests | – | – | Unverified | 1.0 | 
| 242 | http\_library | quorabot | – | – | Unverified | 5.0 | 
| 243 | http\_library | ruby | – | – | Unverified | 1.0 | 
| 244 | http\_library | wget | – | – | Unverified | 1.0 | 
| 245 | http\_library | zendhttpclient | – | – | Unverified | 5.0 | 
| 246 | link\_checker | bitly | – | – | Unverified | 1.0 | 
| 247 | link\_checker | linkchecker | – | – | Unverified | 1.0 | 
| 248 | link\_checker | linklint | – | – | Unverified | 1.0 | 
| 249 | link\_checker | linkscan | – | – | Unverified | 1.0 | 
| 250 | link\_checker | linkwalker | – | – | Unverified | 1.0 | 
| 251 | link\_checker | w3c | – | – | Unverified | 1.0 | 
| 252 | miscellaneous | abevalbot | – | – | Unverified | 7.0 | 
| 253 | miscellaneous | aionbot | – | – | Unverified | 7.0 | 
| 254 | miscellaneous | authory | – | – | Unverified | 5.0 | 
| 255 | miscellaneous | barkrowler | – | – | Unverified | 1.0 | 
| 256 | miscellaneous | bibliotheque\_nacional\_de\_france | – | – | Unverified | 5.0 | 
| 257 | miscellaneous | bling\_erp | – | – | Unverified | 5.0 | 
| 258 | miscellaneous | bomborabot | – | – | Unverified | 1.0 | 
| 259 | miscellaneous | checkmark\_network | – | – | Unverified | 1.0 | 
| 260 | miscellaneous | criticalcssbot | – | – | Unverified | 5.0 | 
| 261 | miscellaneous | cxensebot | – | – | Unverified | 1.0 | 
| 262 | miscellaneous | datanyze | – | – | Unverified | 1.0 | 
| 263 | miscellaneous | docomo | – | – | Unverified | 1.0 | 
| 264 | miscellaneous | dubbotbot | dubbot | – | Unverified | 7.0 | 
| 265 | miscellaneous | easybill\_import\_manager | – | – | Unverified | 5.0 | 
| 266 | miscellaneous | ev\_crawler | headline | – | Unverified | 7.0 | 
| 267 | miscellaneous | google\_apis | google | – | Verified | 1.0 | 
| 268 | miscellaneous | google\_app\_engine | google | – | Developer platform | 1.0 | 
| 269 | miscellaneous | google\_apps\_script | google | – | Developer platform | 1.0 | 
| 270 | miscellaneous | google\_common\_crawler | google | – | Verified | 1.0 | 
| 271 | miscellaneous | google\_favicon | google | – | Verified | 1.0 | 
| 272 | miscellaneous | google\_imageproxy | google | – | Verified | 1.0 | 
| 273 | miscellaneous | google\_other | google | – | Verified | 1.0 | 
| 274 | miscellaneous | google\_pagerenderer | google | – | Verified | 1.0 | 
| 275 | miscellaneous | google\_special\_case\_crawler | google | – | Verified | 1.0 | 
| 276 | miscellaneous | google\_user\_triggered\_fetcher | google | – | User triggered | 1.0 | 
| 277 | miscellaneous | hellowork\_bot | – | – | Unverified | 5.0 | 
| 278 | miscellaneous | hifibot | – | – | Unverified | 5.0 | 
| 279 | miscellaneous | hstspreload\_bot | – | – | Unverified | 5.0 | 
| 280 | miscellaneous | hubspot | – | – | Unverified | 1.0 | 
| 281 | miscellaneous | iboubot | ibou | – | Verified | 7.0 | 
| 282 | miscellaneous | ichiro | – | – | Unverified | 1.0 | 
| 283 | miscellaneous | instapaper | – | – | Unverified | 5.0 | 
| 284 | miscellaneous | isecbot | – | – | Unverified | 1.0 | 
| 285 | miscellaneous | library\_of\_congress\_web\_archiving | – | – | Unverified | 5.0 | 
| 286 | miscellaneous | linkfluence | linkfluence | – | Unverified | 7.0 | 
| 287 | miscellaneous | lydia | – | – | Unverified | 1.0 | 
| 288 | miscellaneous | maverick | – | – | Unverified | 1.0 | 
| 289 | miscellaneous | melonmesabot | – | – | Unverified | 5.0 | 
| 290 | miscellaneous | new\_york\_times\_newsgathering | – | – | Unverified | 5.0 | 
| 291 | miscellaneous | newspaper | – | – | Unverified | 1.0 | 
| 292 | miscellaneous | noibu | – | – | Unverified | 5.0 | 
| 293 | miscellaneous | pro\_sitemaps | pro\_sitemaps | – | Verified | 5.0 | 
| 294 | miscellaneous | qlyzebot | qlyze | – | Unverified | 7.0 | 
| 295 | miscellaneous | rakutenusabot\_image | – | – | Unverified | 5.0 | 
| 296 | miscellaneous | readable | – | – | Unverified | 5.0 | 
| 297 | miscellaneous | retool | retool | – | Verified | 5.0 | 
| 298 | miscellaneous | semanticvisionsbot | semantic\_visions | – | Unverified | 7.0 | 
| 299 | miscellaneous | sentibot | – | – | Unverified | 1.0 | 
| 300 | miscellaneous | sfbot | salesforce | – | Unverified | 7.0 | 
| 301 | miscellaneous | silktidebot | – | – | Unverified | 5.0 | 
| 302 | miscellaneous | similar\_tech | – | – | Unverified | 1.0 | 
| 303 | miscellaneous | skroutzimagebot | skroutz | – | Verified | 5.0 | 
| 304 | miscellaneous | sleepbot | – | – | Unverified | 7.0 | 
| 305 | miscellaneous | sora\_caisse\_pos | – | – | Unverified | 5.0 | 
| 306 | miscellaneous | statistikaustria | – | – | Unverified | 5.0 | 
| 307 | miscellaneous | steeler | – | – | Unverified | 1.0 | 
| 308 | miscellaneous | stripebot | stripe | – | Unverified | 7.0 | 
| 309 | miscellaneous | turnitinbot | – | – | Unverified | 5.0 | 
| 310 | miscellaneous | wappalyzer | – | – | Unverified | 1.0 | 
| 311 | miscellaneous | wikimedia\_citoid | – | – | Unverified | 5.0 | 
| 312 | miscellaneous | wikimedia\_zotero | – | – | Unverified | 5.0 | 
| 313 | miscellaneous | wordpress\_namecheap | – | – | Unverified | 5.0 | 
| 314 | miscellaneous | wovn\_crawler | – | – | Unverified | 5.0 | 
| 315 | miscellaneous | zyborg | – | – | Unverified | 1.0 | 
| 316 | monitoring | 360monitoring | webpros | – | Verified | 5.0 | 
| 317 | monitoring | accessstatus | – | – | Unverified | 5.0 | 
| 318 | monitoring | acquia\_optimize\_monsido | acquia | – | Verified | 5.0 | 
| 319 | monitoring | activecomply\_bot | – | – | Unverified | 5.0 | 
| 320 | monitoring | adagiobot | – | – | Unverified | 5.0 | 
| 321 | monitoring | alertsite | smartbear | – | Verified | 5.0 | 
| 322 | monitoring | app\_insights | microsoft | – | Unverified | 1.0 | 
| 323 | monitoring | area\_360 | – | – | Unverified | 5.0 | 
| 324 | monitoring | audisto\_crawler | audisto | – | Verified | 5.0 | 
| 325 | monitoring | automaton | – | – | Unverified | 5.0 | 
| 326 | monitoring | better\_uptime | betterstack | – | Verified | 5.0 | 
| 327 | monitoring | binarycanary | – | – | Unverified | 5.0 | 
| 328 | monitoring | blogvault | blogvault | – | Verified | 5.0 | 
| 329 | monitoring | boneybadgerbot | – | – | Unverified | 5.0 | 
| 330 | monitoring | brand\_verity | – | – | Unverified | 1.0 | 
| 331 | monitoring | bugsnag | – | – | Unverified | 5.0 | 
| 332 | monitoring | catchpoint | – | – | Unverified | 5.0 | 
| 333 | monitoring | checkbot | – | – | Unverified | 5.0 | 
| 334 | monitoring | checkly | – | – | Unverified | 5.0 | 
| 335 | monitoring | cloudflare | – | – | Unverified | 1.0 | 
| 336 | monitoring | cloudtrellis | foxhound\_systems | – | Verified | 5.0 | 
| 337 | monitoring | cludobot | cludo | – | Verified | 5.0 | 
| 338 | monitoring | contentking | – | – | Unverified | 5.0 | 
| 339 | monitoring | crazy\_egg\_bot | – | – | Unverified | 5.0 | 
| 340 | monitoring | datadog\_synthetic\_monitor | datadog | – | Verified | 1.0 | 
| 341 | monitoring | dotcom\_monitor | – | – | Unverified | 5.0 | 
| 342 | monitoring | drlinkcheck | – | – | Unverified | 5.0 | 
| 343 | monitoring | easydns | – | – | Unverified | 5.0 | 
| 344 | monitoring | elmahio\_uptimebot | elmahio | – | Verified | 5.0 | 
| 345 | monitoring | erepublik\_tools | – | – | Unverified | 5.0 | 
| 346 | monitoring | evo\_uptime\_bot | – | – | Unverified | 5.0 | 
| 347 | monitoring | fdl\_stats\_bot | – | – | Unverified | 5.0 | 
| 348 | monitoring | feedburner | google | – | Unverified | 1.0 | 
| 349 | monitoring | foregenix\_threatview\_webscan | – | – | Unverified | 5.0 | 
| 350 | monitoring | freshpingbot | – | – | Unverified | 1.0 | 
| 351 | monitoring | fullstorybot | – | – | Unverified | 5.0 | 
| 352 | monitoring | ghost\_inspector | sureswiftcapital | – | Verified | 5.0 | 
| 353 | monitoring | googledata | – | – | Unverified | 5.0 | 
| 354 | monitoring | grafana\_labs | – | – | Unverified | 5.0 | 
| 355 | monitoring | gtmetrix | – | – | Unverified | 1.0 | 
| 356 | monitoring | guestpostsbot | – | – | Unverified | 5.0 | 
| 357 | monitoring | hetrixtools | hetrixtools | – | Verified | 5.0 | 
| 358 | monitoring | hosttracker | host-tracker | – | Verified | 5.0 | 
| 359 | monitoring | isdownbot | isdown | – | Verified | 5.0 | 
| 360 | monitoring | jagged\_pixel\_uptime | – | – | Unverified | 5.0 | 
| 361 | monitoring | jetpack | automattic | – | Verified | 5.0 | 
| 362 | monitoring | kargobot\_artemis | – | – | Unverified | 5.0 | 
| 363 | monitoring | kinsta\_bot | – | – | Unverified | 5.0 | 
| 364 | monitoring | linktiger | – | – | Unverified | 5.0 | 
| 365 | monitoring | logicmonitor | – | – | Unverified | 5.0 | 
| 366 | monitoring | macrobondbot | – | – | Unverified | 5.0 | 
| 367 | monitoring | mavifinds\_bot | – | – | Unverified | 5.0 | 
| 368 | monitoring | medialogiabot | medialogia | – | Verified | 5.0 | 
| 369 | monitoring | miniflux | – | – | Unverified | 1.0 | 
| 370 | monitoring | mon\_spark | monspark | – | Verified | 5.0 | 
| 371 | monitoring | monitis | – | – | Unverified | 5.0 | 
| 372 | monitoring | montasticmonitor | – | – | Unverified | 5.0 | 
| 373 | monitoring | netumo | airo | – | Verified | 5.0 | 
| 374 | monitoring | netvigie | – | – | Unverified | 5.0 | 
| 375 | monitoring | newrelic | new\_relic | – | Verified | 5.0 | 
| 376 | monitoring | newrelic\_synthetic\_monitor | new\_relic | – | Verified | 1.0 | 
| 377 | monitoring | nixstats | – | – | Unverified | 5.0 | 
| 378 | monitoring | nodeping | nodeping | – | Verified | 5.0 | 
| 379 | monitoring | ohdear | immutable | – | Verified | 5.0 | 
| 380 | monitoring | onetrust\_cmp\_scanner | – | – | Unverified | 5.0 | 
| 381 | monitoring | onlineornot | – | – | Unverified | 5.0 | 
| 382 | monitoring | outsell\_url\_validator | – | – | Unverified | 5.0 | 
| 383 | monitoring | pandalytics | – | – | Unverified | 1.0 | 
| 384 | monitoring | panopta | – | – | Unverified | 5.0 | 
| 385 | monitoring | parsely | automattic | – | Verified | 5.0 | 
| 386 | monitoring | pdns\_monitor | – | – | Unverified | 5.0 | 
| 387 | monitoring | pingability | – | – | Unverified | 1.0 | 
| 388 | monitoring | pingdom | solarwinds | – | Verified | 1.0 | 
| 389 | monitoring | pingping | – | – | Unverified | 5.0 | 
| 390 | monitoring | proctorio | – | – | Unverified | 1.0 | 
| 391 | monitoring | prtg | – | – | Unverified | 1.0 | 
| 392 | monitoring | pulsetic | designmodo | – | Verified | 5.0 | 
| 393 | monitoring | qualys | qualys | – | Verified | 5.0 | 
| 394 | monitoring | rackspace | – | – | Unverified | 5.0 | 
| 395 | monitoring | retrolistecom | – | – | Unverified | 5.0 | 
| 396 | monitoring | rigor | – | – | Unverified | 5.0 | 
| 397 | monitoring | route53\_health\_check | amazon | – | Verified | 1.0 | 
| 398 | monitoring | se\_ranking\_bot | se\_ranking | – | Verified | 5.0 | 
| 399 | monitoring | sentry\_uptime\_monitoring | sentry | – | Verified | 5.0 | 
| 400 | monitoring | sequelwpbpt | – | – | Unverified | 5.0 | 
| 401 | monitoring | serverdensity | – | – | Unverified | 5.0 | 
| 402 | monitoring | site24x7 | zoho | – | Unverified | 5.0 | 
| 403 | monitoring | site\_improve | – | – | Unverified | 1.0 | 
| 404 | monitoring | siteuptime | siteuptime | – | Verified | 5.0 | 
| 405 | monitoring | solarwinds\_observability | solarwinds | – | Verified | 5.0 | 
| 406 | monitoring | spectate | realify | – | Verified | 5.0 | 
| 407 | monitoring | splunk\_synthetics | – | – | Unverified | 5.0 | 
| 408 | monitoring | stape\_scanner | stape | – | Verified | 5.0 | 
| 409 | monitoring | statuscake | – | – | Unverified | 5.0 | 
| 410 | monitoring | sumologic | – | – | Unverified | 1.0 | 
| 411 | monitoring | termly | – | – | Unverified | 5.0 | 
| 412 | monitoring | updown | updown | – | Verified | 5.0 | 
| 413 | monitoring | uptimerobot | – | – | Unverified | 1.0 | 
| 414 | monitoring | uptimestatistics | – | – | Unverified | 5.0 | 
| 415 | monitoring | uptimia | uptimia | – | Verified | 5.0 | 
| 416 | monitoring | uptrends | uptrends | – | Verified | 5.0 | 
| 417 | monitoring | watchbot | – | – | Unverified | 5.0 | 
| 418 | monitoring | watchful | watchful | – | Verified | 5.0 | 
| 419 | monitoring | web\_checker | – | – | Unverified | 5.0 | 
| 420 | monitoring | webmonitor | – | – | Unverified | 5.0 | 
| 421 | monitoring | webpagetest | – | – | Unverified | 5.0 | 
| 422 | monitoring | websitepulse | – | – | Unverified | 5.0 | 
| 423 | monitoring | wormly | – | – | Unverified | 5.0 | 
| 424 | monitoring | wp\_umbrella | wp\_umbrella | – | Verified | 5.0 | 
| 425 | monitoring | wpmu\_dev\_broken\_link\_checker | incsub | – | Verified | 5.0 | 
| 426 | monitoring | wpmudev\_uptime\_monitor | wpmudev | – | Verified | 5.0 | 
| 427 | page\_preview | automattic\_tumblr | – | – | Unverified | 5.0 | 
| 428 | page\_preview | bluesky\_app | – | – | Unverified | 5.0 | 
| 429 | page\_preview | fastmail\_bot | – | – | Unverified | 5.0 | 
| 430 | page\_preview | hubspot\_page\_fetcher | – | – | Unverified | 5.0 | 
| 431 | page\_preview | linksindexerbot | kalpraj\_solutions | – | Verified | 5.0 | 
| 432 | page\_preview | loomlybot | – | – | Unverified | 5.0 | 
| 433 | page\_preview | opengraphbot | – | – | Unverified | 5.0 | 
| 434 | page\_preview | orlo\_link\_preview | – | – | Unverified | 5.0 | 
| 435 | page\_preview | ozon\_web\_grabber | – | – | Unverified | 5.0 | 
| 436 | page\_preview | press\_engine\_bot | pressengine | – | Verified | 5.0 | 
| 437 | page\_preview | shortwave\_image\_fetcher | – | – | Unverified | 5.0 | 
| 438 | page\_preview | skypeuripreview | – | – | Unverified | 5.0 | 
| 439 | page\_preview | slackbotlinkexpanding | slack | – | Unverified | 5.0 | 
| 440 | page\_preview | steam\_chat | – | – | Unverified | 5.0 | 
| 441 | page\_preview | tickaroo\_link\_preview | tickaroo | – | User triggered | 7.0 | 
| 442 | page\_preview | wordcountbot | – | – | Unverified | 5.0 | 
| 443 | page\_preview | yahoocache | – | – | Unverified | 5.0 | 
| 444 | page\_preview | yahoolinkpreview | – | – | Unverified | 5.0 | 
| 445 | scraping\_framework | booko | – | – | Unverified | 1.0 | 
| 446 | scraping\_framework | firecrawl | firecrawl | – | Unverified | 6.1 | 
| 447 | scraping\_framework | grub | – | – | Unverified | 1.0 | 
| 448 | scraping\_framework | harvester | – | – | Unverified | 1.0 | 
| 449 | scraping\_framework | hatena | – | – | Unverified | 1.0 | 
| 450 | scraping\_framework | jaunt | – | – | Unverified | 6.1 | 
| 451 | scraping\_framework | jscrawler | – | – | Unverified | 7.0 | 
| 452 | scraping\_framework | nimbostratus | – | – | Unverified | 1.0 | 
| 453 | scraping\_framework | phpcrawl | – | – | Unverified | 1.0 | 
| 454 | scraping\_framework | scrapy | – | – | Unverified | 1.0 | 
| 455 | scraping\_framework | snoopy | – | – | Unverified | 1.0 | 
| 456 | search\_engine | 360spider | – | – | Unverified | 5.0 | 
| 457 | search\_engine | acme\_spider | – | – | Unverified | 5.0 | 
| 458 | search\_engine | affiliate\_crawler | – | – | Unverified | 5.0 | 
| 459 | search\_engine | algolia | algolia | – | Verified | 5.0 | 
| 460 | search\_engine | allafrica\_crawler | – | – | Unverified | 5.0 | 
| 461 | search\_engine | almaden | – | – | Unverified | 5.0 | 
| 462 | search\_engine | amazonauditspider | – | – | Unverified | 5.0 | 
| 463 | search\_engine | amzn\_searchbot | amazon | – | Verified | 6.1 | 
| 464 | search\_engine | appengine | – | – | Unverified | 5.0 | 
| 465 | search\_engine | applebot | apple | – | Verified | 1.0 | 
| 466 | search\_engine | architext | – | – | Unverified | 5.0 | 
| 467 | search\_engine | asurioncrawler | – | – | Unverified | 5.0 | 
| 468 | search\_engine | atomz | – | – | Unverified | 5.0 | 
| 469 | search\_engine | baidu | baidu | – | Verified | 1.0 | 
| 470 | search\_engine | baiduspidermobile | – | – | Unverified | 5.0 | 
| 471 | search\_engine | bingbot | microsoft | – | Verified | 1.0 | 
| 472 | search\_engine | book\_searcher | – | – | Unverified | 5.0 | 
| 473 | search\_engine | bravebot | brave | – | Unverified | 6.1 | 
| 474 | search\_engine | channel3bot | channel3 | – | Verified | 6.0 | 
| 475 | search\_engine | coveobot | – | – | Unverified | 5.0 | 
| 476 | search\_engine | crawlson | – | – | Unverified | 5.0 | 
| 477 | search\_engine | cydralspider | – | – | Unverified | 5.0 | 
| 478 | search\_engine | dataforseobot | dataforseo | – | Verified | 1.0 | 
| 479 | search\_engine | dataprovider\_com | – | – | Unverified | 5.0 | 
| 480 | search\_engine | daum | – | – | Unverified | 5.0 | 
| 481 | search\_engine | duckduckbot | duckduckgo | – | Verified | 1.0 | 
| 482 | search\_engine | duckduckgo\_favicons\_bot | duckduckgo | – | Verified | 1.0 | 
| 483 | search\_engine | emcspider | – | – | Unverified | 5.0 | 
| 484 | search\_engine | etaospider | – | – | Unverified | 5.0 | 
| 485 | search\_engine | evensi | – | – | Unverified | 3.2 | 
| 486 | search\_engine | exasearchbot | exa | – | Unverified | 7.0 | 
| 487 | search\_engine | fastenterprise | – | – | Unverified | 5.0 | 
| 488 | search\_engine | fastwebcrawler | – | – | Unverified | 5.0 | 
| 489 | search\_engine | freespoke | – | – | Unverified | 5.0 | 
| 490 | search\_engine | funnelback | – | – | Unverified | 5.0 | 
| 491 | search\_engine | generic\_crawler | – | – | Unverified | 5.0 | 
| 492 | search\_engine | generic\_search\_bot | – | – | Unverified | 5.0 | 
| 493 | search\_engine | gigabot | – | – | Unverified | 5.0 | 
| 494 | search\_engine | google\_http\_java\_client | – | – | Unverified | 5.0 | 
| 495 | search\_engine | google\_scholar | – | – | Unverified | 5.0 | 
| 496 | search\_engine | google\_storebot | google | – | Verified | 1.0 | 
| 497 | search\_engine | google\_web\_preview | google | – | Verified | 1.0 | 
| 498 | search\_engine | googlebot | google | – | Verified | 1.0 | 
| 499 | search\_engine | googlebot\_ezweb\_mobile | – | – | Unverified | 5.0 | 
| 500 | search\_engine | googlebotadwordsmobile | – | – | Unverified | 5.0 | 
| 501 | search\_engine | googlebotimage | – | – | Unverified | 5.0 | 
| 502 | search\_engine | googlebotimages | google | – | Verified | 5.0 | 
| 503 | search\_engine | googlebotmobile | – | – | Unverified | 5.0 | 
| 504 | search\_engine | googlebotsimple | – | – | Unverified | 5.0 | 
| 505 | search\_engine | googlebotvideos | google | – | Verified | 5.0 | 
| 506 | search\_engine | googlesearchappliance | – | – | Unverified | 5.0 | 
| 507 | search\_engine | googlewebmastertools | – | – | Unverified | 5.0 | 
| 508 | search\_engine | gsitecrawler | – | – | Unverified | 5.0 | 
| 509 | search\_engine | helpfeel\_notabot | – | – | Unverified | 5.0 | 
| 510 | search\_engine | hypemachine | – | – | Unverified | 5.0 | 
| 511 | search\_engine | jobswithgptcom\_bot | sspworks | – | Verified | 5.0 | 
| 512 | search\_engine | kagi | kagiinc | – | Verified | 5.0 | 
| 513 | search\_engine | level\_9\_search\_bot | – | – | Unverified | 5.0 | 
| 514 | search\_engine | linespider | line | – | Verified | 1.0 | 
| 515 | search\_engine | linguee | – | – | Unverified | 1.0 | 
| 516 | search\_engine | magibot | – | – | Unverified | 5.0 | 
| 517 | search\_engine | mailru | – | – | Unverified | 1.0 | 
| 518 | search\_engine | marginaliabot | marginaliasearch | – | Verified | 5.0 | 
| 519 | search\_engine | mars\_finder | – | – | Unverified | 5.0 | 
| 520 | search\_engine | mauibot | – | – | Unverified | 1.0 | 
| 521 | search\_engine | microsoft\_preview | microsoft | – | Verified | 1.0 | 
| 522 | search\_engine | mixi\_check | – | – | Unverified | 5.0 | 
| 523 | search\_engine | mnogosearch | – | – | Unverified | 5.0 | 
| 524 | search\_engine | momspider | – | – | Unverified | 5.0 | 
| 525 | search\_engine | mrgbot | – | – | Unverified | 5.0 | 
| 526 | search\_engine | msnbot | microsoft | – | Verified | 1.0 | 
| 527 | search\_engine | naver | naver | – | Verified | 1.0 | 
| 528 | search\_engine | neevabot | – | – | Unverified | 5.0 | 
| 529 | search\_engine | newsnow | – | – | Unverified | 5.0 | 
| 530 | search\_engine | ntt\_docomo\_foma\_crawler | – | – | Unverified | 5.0 | 
| 531 | search\_engine | ntt\_docomo\_mova\_crawler | – | – | Unverified | 5.0 | 
| 532 | search\_engine | ntt\_docomo\_yahoo\_au\_crawler | – | – | Unverified | 5.0 | 
| 533 | search\_engine | ntt\_docomo\_yahoo\_docomo\_crawler | – | – | Unverified | 5.0 | 
| 534 | search\_engine | ntt\_docomo\_yahoo\_softbank\_crawler | – | – | Unverified | 5.0 | 
| 535 | search\_engine | objectssearch | – | – | Unverified | 5.0 | 
| 536 | search\_engine | ontospider | – | – | Unverified | 5.0 | 
| 537 | search\_engine | oracleultrasearch | – | – | Unverified | 5.0 | 
| 538 | search\_engine | pangubot | – | – | Unverified | 7.0 | 
| 539 | search\_engine | paqlebot | paqle | – | Unverified | 7.0 | 
| 540 | search\_engine | petalbot | huawei | – | Verified | 1.0 | 
| 541 | search\_engine | potions | – | – | Unverified | 5.0 | 
| 542 | search\_engine | queryseekerspider | – | – | Unverified | 5.0 | 
| 543 | search\_engine | seekportbot | seekport | – | Verified | 1.0 | 
| 544 | search\_engine | semanticscholarbot | – | – | Unverified | 1.0 | 
| 545 | search\_engine | serverhunter | serverhunter | – | Verified | 5.0 | 
| 546 | search\_engine | seznam | seznam | – | Unverified | 5.0 | 
| 547 | search\_engine | sistrixcrawler | – | – | Unverified | 5.0 | 
| 548 | search\_engine | site\_search\_360 | zoovu | – | Verified | 5.0 | 
| 549 | search\_engine | smtnetpmbot | – | – | Unverified | 5.0 | 
| 550 | search\_engine | sogou | sogou | – | Verified | 1.0 | 
| 551 | search\_engine | sosospider | – | – | Unverified | 5.0 | 
| 552 | search\_engine | strata2crawler | – | – | Unverified | 5.0 | 
| 553 | search\_engine | testspider | – | – | Unverified | 5.0 | 
| 554 | search\_engine | tivraspider | – | – | Unverified | 5.0 | 
| 555 | search\_engine | trendictionbot | – | – | Unverified | 1.0 | 
| 556 | search\_engine | viacom | – | – | Unverified | 5.0 | 
| 557 | search\_engine | webcrawler | – | – | Unverified | 7.0 | 
| 558 | search\_engine | webindex | – | – | Unverified | 5.0 | 
| 559 | search\_engine | willow | – | – | Unverified | 5.0 | 
| 560 | search\_engine | yahoo | yahoo | – | Verified | 1.0 | 
| 561 | search\_engine | yahoo\_mobile\_nokia | – | – | Unverified | 5.0 | 
| 562 | search\_engine | yahoofeedseeker | – | – | Unverified | 5.0 | 
| 563 | search\_engine | yahoojapan | – | – | Unverified | 5.0 | 
| 564 | search\_engine | yahoolinkexpanderslingstone | – | – | Unverified | 5.0 | 
| 565 | search\_engine | yahoopipes | – | – | Unverified | 5.0 | 
| 566 | search\_engine | yahooseeker | – | – | Unverified | 5.0 | 
| 567 | search\_engine | yahooslurp | yahoo | – | Unverified | 5.0 | 
| 568 | search\_engine | yandexbot | yandex | – | Verified | 1.0 | 
| 569 | search\_engine | yandeximages | – | – | Unverified | 5.0 | 
| 570 | search\_engine | yisouspider | – | – | Unverified | 3.2 | 
| 571 | search\_engine | youdaobot | – | – | Unverified | 5.0 | 
| 572 | search\_engine | zoominfobot | – | – | Unverified | 5.0 | 
| 573 | search\_engine | zumbot | – | – | Unverified | 5.0 | 
| 574 | security | acunetix | – | – | Unverified | 1.0 | 
| 575 | security | aikido | – | – | Unverified | 6.1 | 
| 576 | security | bitsightbot | bitsight | – | Unverified | 7.0 | 
| 577 | security | black\_duck\_fast\_dynamic | synopsys | – | Verified | 5.0 | 
| 578 | security | blockaid | – | – | Unverified | 5.0 | 
| 579 | security | bushbaby | – | – | Unverified | 5.0 | 
| 580 | security | cert\_chief | – | – | Unverified | 5.0 | 
| 581 | security | comodo | – | – | Unverified | 1.0 | 
| 582 | security | cookie\_hub | cookiehub | – | Verified | 5.0 | 
| 583 | security | cookiebot | – | – | Unverified | 5.0 | 
| 584 | security | cookiemaestro | – | – | Unverified | 5.0 | 
| 585 | security | detectify | – | – | Verified | 1.0 | 
| 586 | security | google\_safety | – | – | Unverified | 5.0 | 
| 587 | security | google\_trust\_services | – | – | Unverified | 5.0 | 
| 588 | security | jumio | jumio | – | Verified | 5.0 | 
| 589 | security | legalmonster | – | – | Unverified | 5.0 | 
| 590 | security | letsencrypt | – | – | Unverified | 5.0 | 
| 591 | security | netcraft | – | – | Unverified | 5.0 | 
| 592 | security | paloalto | paloalto | – | Unverified | 6.1 | 
| 593 | security | pci\_qualys | qualys | – | Verified | 5.0 | 
| 594 | security | project\_honeypot | – | – | Unverified | 5.0 | 
| 595 | security | project\_shield\_urlcheck | – | – | Unverified | 5.0 | 
| 596 | security | reward\_gateway | – | – | Unverified | 5.0 | 
| 597 | security | riddler | – | – | Unverified | 1.0 | 
| 598 | security | scanalert | – | – | Unverified | 5.0 | 
| 599 | security | scanpower | – | – | Unverified | 5.0 | 
| 600 | security | securityheaders | probely | – | Verified | 5.0 | 
| 601 | security | sentry | sentry | – | Verified | 5.0 | 
| 602 | security | sitelock | – | – | Unverified | 5.0 | 
| 603 | security | splunk\_attack\_analyzer | – | – | Unverified | 5.0 | 
| 604 | security | subjack | – | – | Unverified | 6.1 | 
| 605 | security | sucuri | – | – | Unverified | 5.0 | 
| 606 | security | trufflehog | – | – | Unverified | 6.1 | 
| 607 | security | webtotem | – | – | Unverified | 5.0 | 
| 608 | security | wordpress\_scanner | – | – | Unverified | 1.0 | 
| 609 | seo | addthis | – | – | Unverified | 5.0 | 
| 610 | seo | affsignalcrawler | affsignal | – | Unverified | 7.0 | 
| 611 | seo | agency\_analytics\_crawler | agencyanalytics | – | Verified | 5.0 | 
| 612 | seo | ahrefssiteaudit | – | – | Unverified | 5.0 | 
| 613 | seo | alexabot | amazon | – | Verified | 1.0 | 
| 614 | seo | amazonauditbot | – | – | Unverified | 5.0 | 
| 615 | seo | amazonauditbot\_mobile | – | – | Unverified | 5.0 | 
| 616 | seo | amazonbot | amazon | – | Verified | 1.0 | 
| 617 | seo | attracta | – | – | Unverified | 5.0 | 
| 618 | seo | avantgo | – | – | Unverified | 5.0 | 
| 619 | seo | blexbot | – | – | Unverified | 1.0 | 
| 620 | seo | bordermanager | – | – | Unverified | 5.0 | 
| 621 | seo | botify | – | – | Verified | 1.0 | 
| 622 | seo | caliperbot | – | – | Unverified | 5.0 | 
| 623 | seo | cf\_digicert\_dcv | – | – | Unverified | 5.0 | 
| 624 | seo | claritybot | seoclarity | – | Unverified | 6.1 | 
| 625 | seo | clickagy | – | – | Unverified | 1.0 | 
| 626 | seo | cliqzbot | – | – | Unverified | 1.0 | 
| 627 | seo | coccoc | – | – | Unverified | 1.0 | 
| 628 | seo | cognitiveseo | – | – | Unverified | 5.0 | 
| 629 | seo | crawler4j | – | – | Unverified | 1.0 | 
| 630 | seo | dataforseo\_siteauditor | dataforseo | – | Verified | 5.0 | 
| 631 | seo | deepcrawl | lumar | – | Verified | 1.0 | 
| 632 | seo | digext | – | – | Unverified | 5.0 | 
| 633 | seo | digicert\_dcv | digicert | – | Verified | 5.0 | 
| 634 | seo | dotbot | – | – | Unverified | 1.0 | 
| 635 | seo | ezoicbot | – | – | Unverified | 5.0 | 
| 636 | seo | ezooms | – | – | Unverified | 1.0 | 
| 637 | seo | garlik | – | – | Unverified | 1.0 | 
| 638 | seo | gomez | – | – | Unverified | 5.0 | 
| 639 | seo | google\_adwords\_express | – | – | Unverified | 5.0 | 
| 640 | seo | google\_adwords\_instant | – | – | Unverified | 5.0 | 
| 641 | seo | huckabot | huckabuy | – | Verified | 5.0 | 
| 642 | seo | inktomi\_slurp | – | – | Unverified | 5.0 | 
| 643 | seo | linkdex | – | – | Unverified | 1.0 | 
| 644 | seo | marketgoo | – | – | Unverified | 5.0 | 
| 645 | seo | mediatoolkitbot | – | – | Unverified | 1.0 | 
| 646 | seo | megaindex | – | – | Unverified | 1.0 | 
| 647 | seo | mj12bot | majestic | – | Unverified | 1.0 | 
| 648 | seo | mojeek | – | – | Unverified | 1.0 | 
| 649 | seo | mushilabs\_clearscopebot | mushi\_labs | – | Verified | 5.0 | 
| 650 | seo | never\_converting\_netscape | – | – | Unverified | 5.0 | 
| 651 | seo | nitro | nitropack | – | Verified | 5.0 | 
| 652 | seo | oncrawl | oncrawl | – | Verified | 5.0 | 
| 653 | seo | online\_webceo\_bot | webceo | – | Verified | 5.0 | 
| 654 | seo | prerender | saasgroup | – | Unverified | 5.0 | 
| 655 | seo | psbot | – | – | Unverified | 1.0 | 
| 656 | seo | revvim | – | – | Unverified | 5.0 | 
| 657 | seo | rogerbot | – | – | Unverified | 1.0 | 
| 658 | seo | schmozilla | – | – | Unverified | 5.0 | 
| 659 | seo | searchatlas\_bot | – | – | Unverified | 5.0 | 
| 660 | seo | semrush\_siteauditbot | semrush | – | Verified | 5.0 | 
| 661 | seo | semrushbot | semrush | – | Unverified | 1.0 | 
| 662 | seo | seo4ajax | – | – | Unverified | 5.0 | 
| 663 | seo | seo\_audit\_check\_bot | webceo | – | Verified | 5.0 | 
| 664 | seo | seobilitybot | – | – | Unverified | 5.0 | 
| 665 | seo | serankingbacklinksbot | seranking | – | Verified | 6.1 | 
| 666 | seo | serpstatbot | – | – | Unverified | 1.0 | 
| 667 | seo | siege | – | – | Unverified | 5.0 | 
| 668 | seo | sitecheck\_sitecrawl | siteimprove | – | Verified | 5.0 | 
| 669 | seo | siteimprove\_linkcheck | siteimprove | – | Verified | 5.0 | 
| 670 | seo | study\_partner | – | – | Unverified | 1.0 | 
| 671 | seo | tin\_eye | – | – | Unverified | 1.0 | 
| 672 | seo | tiny\_rss | – | – | Unverified | 1.0 | 
| 673 | seo | trellis\_services | – | – | Unverified | 5.0 | 
| 674 | seo | webmetrics | – | – | Unverified | 5.0 | 
| 675 | seo | yacy | – | – | Unverified | 1.0 | 
| 676 | seo | yahoo\_jp\_seo | – | – | Unverified | 5.0 | 
| 677 | seo | yanga | – | – | Unverified | 1.0 | 
| 678 | social\_media | discordbot | – | – | Unverified | 1.0 | 
| 679 | social\_media | echoboxbot | – | – | Unverified | 1.0 | 
| 680 | social\_media | facebook | facebook | – | Verified | 1.0 | 
| 681 | social\_media | facebook\_webhooks | facebook | – | Unverified | 6.1 | 
| 682 | social\_media | facebot | – | – | Unverified | 1.0 | 
| 683 | social\_media | linkedin | microsoft | – | Verified | 1.0 | 
| 684 | social\_media | pinterest | pinterest | – | Verified | 1.0 | 
| 685 | social\_media | redditbot | – | – | Unverified | 1.0 | 
| 686 | social\_media | slack\_images | slack | – | Unverified | 1.0 | 
| 687 | social\_media | slackbot | slack | – | Unverified | 1.0 | 
| 688 | social\_media | snapchat | snap | – | Unverified | 1.0 | 
| 689 | social\_media | telegram | telegram | – | Verified | 1.0 | 
| 690 | social\_media | tiktok | bytedance | – | Verified | 3.3 | 
| 691 | social\_media | twitter | x | – | Verified | 1.0 | 
| 692 | social\_media | whatsapp | facebook | – | Unverified | 1.0 | 
| 693 | webhooks | 2checkout | – | – | Unverified | 5.0 | 
| 694 | webhooks | adyen | adyen | – | Verified | 5.0 | 
| 695 | webhooks | aftership\_magento\_2 | – | – | Unverified | 5.0 | 
| 696 | webhooks | akismet | – | – | Unverified | 5.0 | 
| 697 | webhooks | bitbucket | atlassian | – | Verified | 5.0 | 
| 698 | webhooks | chargebee | – | – | Unverified | 5.0 | 
| 699 | webhooks | coinbase | – | – | Unverified | 5.0 | 
| 700 | webhooks | cronjob | – | – | Unverified | 5.0 | 
| 701 | webhooks | easycron | easycron | – | Verified | 5.0 | 
| 702 | webhooks | exodus\_movement | – | – | Unverified | 5.0 | 
| 703 | webhooks | gopay | – | – | Unverified | 5.0 | 
| 704 | webhooks | integromatbot | make | – | Verified | 5.0 | 
| 705 | webhooks | mainwp | – | – | Unverified | 5.0 | 
| 706 | webhooks | make\_platform | make | – | Verified | 5.0 | 
| 707 | webhooks | managewp | godaddy | – | Verified | 5.0 | 
| 708 | webhooks | metorik | – | – | Unverified | 5.0 | 
| 709 | webhooks | modular\_ds | – | – | Unverified | 5.0 | 
| 710 | webhooks | molliebot | – | – | Unverified | 5.0 | 
| 711 | webhooks | omnisend | omnisend | – | Verified | 5.0 | 
| 712 | webhooks | paypal | paypal | – | Verified | 5.0 | 
| 713 | webhooks | printfriendly | – | – | Unverified | 5.0 | 
| 714 | webhooks | sendgrid | – | – | Unverified | 5.0 | 
| 715 | webhooks | shopify\_captain\_hook | – | – | Unverified | 5.0 | 
| 716 | webhooks | snipcart | – | – | Unverified | 5.0 | 
| 717 | webhooks | spark\_shipping | – | – | Unverified | 5.0 | 
| 718 | webhooks | sparkpost | – | – | Unverified | 5.0 | 
| 719 | webhooks | stripe | stripe | – | Verified | 5.0 | 
| 720 | webhooks | svix\_webhooks | svix | – | Verified | 5.0 | 
| 721 | webhooks | tickaroo\_webhook | tickaroo | – | User triggered | 7.0 | 
| 722 | webhooks | trustly | – | – | Unverified | 5.0 | 
| 723 | webhooks | twilioproxy | – | – | Unverified | 5.0 | 
| 724 | webhooks | vaultpress | automattic | – | Verified | 5.0 | 
| 725 | webhooks | wordline | – | – | Unverified | 5.0 | 
| 726 | webhooks | worldpay | – | – | Unverified | 5.0 | 
| 727 | webhooks | wp\_time\_capsule | – | – | Unverified | 5.0 | 
| 728 | webhooks | wp\_umbrella\_bot | wp\_umbrella | – | Verified | 5.0 | 
| 729 | webhooks | yokoy\_group | – | – | Unverified | 5.0 | 
| 730 | webhooks | zapier | – | – | Unverified | 5.0 | 
| 731 | webhooks | zendesk\_webhook | – | – | Unverified | 5.0 | 

## Bots verified through Web Bot Authentication
<a name="aws-managed-rule-groups-bot-directory-wba"></a>

**Last updated:** 2026-12-09

Bots that use Web Bot Authentication (WBA) sign their requests with a cryptographic key that their operator registers with AWS. The rule group verifies the signature on each request against the registered key, and adds the label `bot:web_bot_auth:verified` in addition to the labels in the table. AWS adds and removes WBA bots independently of rule group versions, so a bot can appear in this table without a new version of the rule group. WBA verification requires version 4.0 or later of the rule group for CloudFront distributions, and version 6.0 or later for Regional resources. For more information about WBA, see [Web bot authentication for AI agents](waf-bot-control.md#waf-bot-ai-agents). 

Some bots appear in both tables, because the rule group can recognize them by signature and also verify them through WBA. 


| \# | Category | Bot | Organization | Intent | Verification | 
| --- | --- | --- | --- | --- | --- | 
| 1 | ai | agenticalexa | amazon.dev | ai\_assistant | User triggered | 
| 2 | ai | agi\_agent | agi\_inc | ai\_assistant | User triggered | 
| 3 | ai | ai\_search | cloudflare | search | Verified | 
| 4 | ai | ai\_search\_external | cloudflare | search | Verified | 
| 5 | ai | aiwebindex | lyrenth | search | Verified | 
| 6 | ai | anchor\_browser | anchor | ai\_assistant | User triggered | 
| 7 | ai | aws\_agentcore\_ap\_northeast\_1 | amazon | ai\_assistant | User triggered | 
| 8 | ai | aws\_agentcore\_ap\_northeast\_2 | amazon | ai\_assistant | User triggered | 
| 9 | ai | aws\_agentcore\_ap\_south\_1 | amazon | ai\_assistant | User triggered | 
| 10 | ai | aws\_agentcore\_ap\_southeast\_1 | amazon | ai\_assistant | User triggered | 
| 11 | ai | aws\_agentcore\_ap\_southeast\_2 | amazon | ai\_assistant | User triggered | 
| 12 | ai | aws\_agentcore\_ca\_central\_1 | amazon | ai\_assistant | User triggered | 
| 13 | ai | aws\_agentcore\_eu\_central\_1 | amazon | ai\_assistant | User triggered | 
| 14 | ai | aws\_agentcore\_eu\_north\_1 | amazon | ai\_assistant | User triggered | 
| 15 | ai | aws\_agentcore\_eu\_west\_1 | amazon | ai\_assistant | User triggered | 
| 16 | ai | aws\_agentcore\_eu\_west\_2 | amazon | ai\_assistant | User triggered | 
| 17 | ai | aws\_agentcore\_eu\_west\_3 | amazon | ai\_assistant | User triggered | 
| 18 | ai | aws\_agentcore\_us\_east\_1 | amazon | ai\_assistant | User triggered | 
| 19 | ai | aws\_agentcore\_us\_east\_2 | amazon | ai\_assistant | User triggered | 
| 20 | ai | aws\_agentcore\_us\_west\_2 | amazon | ai\_assistant | User triggered | 
| 21 | ai | browserbase | browserbase | ai\_assistant | User triggered | 
| 22 | ai | cartai\_agentic\_commerce\_as\_a\_service | cartai | ai\_assistant | User triggered | 
| 23 | ai | chatgpt\_agent | openai | ai\_assistant | User triggered | 
| 24 | ai | cledara\_saas\_management\_agent | cledara | ai\_assistant | User triggered | 
| 25 | ai | cloudsurf | shopify | ai\_assistant | User triggered | 
| 26 | ai | duckassistbot | duckduckgo | ai\_assistant | User triggered | 
| 27 | ai | exauser | exa | ai\_assistant | User triggered | 
| 28 | ai | firmlyai\_bot | firmly | ai\_assistant | User triggered | 
| 29 | ai | grokbot | spacexai | ai\_assistant | User triggered | 
| 30 | ai | henry\_shopping\_agent | henry\_labs | ai\_assistant | User triggered | 
| 31 | ai | isonai\_user | isonai | ai\_assistant | User triggered | 
| 32 | ai | kernel | kernel | ai\_assistant | User triggered | 
| 33 | ai | kernel\_search | kernel\_technologies\_inc | search | Verified | 
| 34 | ai | klaviyoaibot | klaviyo | ai\_assistant | User triggered | 
| 35 | ai | manus\_bot | manus | ai\_assistant | User triggered | 
| 36 | ai | muse | meta | ai\_assistant | User triggered | 
| 37 | ai | nava\_labs\_asp\_dev | nava\_labs | ai\_assistant | User triggered | 
| 38 | ai | nekuda\_payment\_executor | nekuda | ai\_assistant | User triggered | 
| 39 | ai | shap\_user | parallel\_ai | ai\_assistant | User triggered | 
| 40 | ai | shapbot | parallel\_ai | search | Verified | 
| 41 | ai | visually\_io\_shopify\_editor | visually\_io | ai\_assistant | User triggered | 
| 42 | ai | youbot | you\_com | search | Verified | 
| 43 | ai | zipchat\_bot | zipchat | ai\_assistant | User triggered | 
| 44 | content\_fetcher | amazon\_product\_discovery | amazon | – | Verified | 
| 45 | content\_fetcher | artsdata\_crawler | culture\_creates | – | Verified | 
| 46 | content\_fetcher | audd | audd\_llc | – | User triggered | 
| 47 | content\_fetcher | blogtrottr | blogtrottr | – | Verified | 
| 48 | content\_fetcher | cloudflare\_browser\_run | cloudflare | – | User triggered | 
| 49 | content\_fetcher | cloudflare\_crawler | cloudflare | – | Verified | 
| 50 | content\_fetcher | dlvrit\_fetcher | dlvr\_it | – | Verified | 
| 51 | content\_fetcher | ghostexplore | ghost | – | Verified | 
| 52 | content\_fetcher | google\_storebot | google | – | Verified | 
| 53 | content\_fetcher | harkbot | hark | – | Verified | 
| 54 | content\_fetcher | hunter\_logos | hunter\_web\_services\_inc | – | Verified | 
| 55 | content\_fetcher | impactcindagent | impact | – | Verified | 
| 56 | content\_fetcher | keldannewscrawler | keldan\_ehf | – | Verified | 
| 57 | content\_fetcher | link\_cli | link | – | User triggered | 
| 58 | content\_fetcher | mediaboardbot | mediaboard | – | Verified | 
| 59 | content\_fetcher | panachebot | panache | – | Verified | 
| 60 | content\_fetcher | particlenewsbot | particle\_news | – | Verified | 
| 61 | content\_fetcher | payhawk\_invoice\_fetching\_agent | payhawk | – | User triggered | 
| 62 | content\_fetcher | payroll\_bot | adp | – | User triggered | 
| 63 | content\_fetcher | riggle | riggleapi | – | User triggered | 
| 64 | content\_fetcher | strivve\_automation | strivve | – | Verified | 
| 65 | content\_fetcher | tnothesiscrawler | tno | – | Verified | 
| 66 | content\_fetcher | windowsforum\_ai | windowsforum | – | Verified | 
| 67 | content\_fetcher | yahoo\_mail | yahoo | – | Verified | 
| 68 | miscellaneous | builtwith | builtwith | – | Verified | 
| 69 | miscellaneous | cybaa\_bot | cybaa | – | Verified | 
| 70 | miscellaneous | known\_agent | known\_agents | – | Verified | 
| 71 | monitoring | brynson\_compliance\_bot | brynson | – | Verified | 
| 72 | monitoring | cloudflare\_customerslo\_prober | cloudflare | – | Verified | 
| 73 | monitoring | cloudflare\_customerslo\_prober\_staging | cloudflare | – | Verified | 
| 74 | monitoring | cloudflare\_radar | cloudflare | – | Verified | 
| 75 | monitoring | cloudflare\_robots\_api | cloudflare | – | Verified | 
| 76 | monitoring | comscore\_crawler | comscore | – | Verified | 
| 77 | monitoring | consentcheck\_bot | consentcheck | – | Verified | 
| 78 | monitoring | daric2 | cloudflare | – | Verified | 
| 79 | monitoring | daric3 | cloudflare | – | Verified | 
| 80 | monitoring | daric4 | cloudflare | – | Verified | 
| 81 | monitoring | flyingpress | flyingweb\_llc | – | Verified | 
| 82 | monitoring | pandalytics | domainsbot | – | Verified | 
| 83 | monitoring | playpatrol | createit | – | Verified | 
| 84 | monitoring | qatechbot | qa\_tech | – | Verified | 
| 85 | monitoring | redirect\_pizza\_destination\_monitor | enflow\_bv | – | Verified | 
| 86 | monitoring | spyglasses | spyglasses | – | Verified | 
| 87 | monitoring | warmlyyours\_bot | warmlyyours | – | Verified | 
| 88 | page\_preview | instant\_slackbot | instant | – | Verified | 
| 89 | scraping\_framework | apify\_website\_content\_crawler | apify | – | Verified | 
| 90 | search\_engine | channel3bot | channel3 | – | Verified | 
| 91 | search\_engine | duckduckbot | duckduckgo | – | Verified | 
| 92 | search\_engine | exasearchbot | exa | – | Verified | 
| 93 | search\_engine | isonsearchbot | isonai | – | Verified | 
| 94 | security | arachnid\_shield\_api | canadian\_centre\_for\_child\_protection | – | Verified | 
| 95 | security | cloudflare\_web\_scanner | cloudflare | – | Verified | 
| 96 | security | easyscan | codire\_gmbh | – | Verified | 
| 97 | security | zvelo | zvelo | – | Verified | 
| 98 | seo | ahrefsbot | ahrefs | – | Verified | 

## Column descriptions
<a name="aws-managed-rule-groups-bot-directory-columns"></a>
+ **Category**, **Organization**, and **Intent** – The values of the `bot:category`, `bot:organization`, and `bot:intent` labels. A dash (–) means that the rule group doesn't add that label for the bot. For a description of each label, see [Bot Control labels](aws-managed-rule-groups-bot.md#aws-managed-rule-groups-bot-labels-rg). 
+ **Bot** – The value of the `bot:name` label that the rule group adds for the bot. 
+ **Verification** – Whether the rule group confirms that the request comes from the bot it claims to be. For example, it checks the source IP address against the ranges that the bot's operator publishes. Verification doesn't mean that the rule group allows the bot. For bots in the WBA table, the rule group checks the signature on the request against the key that the bot's operator registered. Verification doesn't mean that the rule group allows the bot. The rules decide what happens to each category of bot, as described in [Bot Control rules listing](aws-managed-rule-groups-bot.md#aws-managed-rule-groups-bot-rules). The column has these values: 
  + **Verified** – The rule group verifies the bot and adds the label `bot:verified`. 
  + **Unverified** – The bot identifies itself, so the rule group can name and categorize it, but the bot doesn't publish anything the rule group can verify it against. The rule group adds the label `bot:unverified`. The rule group also adds this label to a request that claims to come from a verified, user triggered, or developer platform bot but fails verification. A bot listed here as verified can therefore appear in your logs as unverified. 
  + **User triggered** – The rule group verifies the bot, but end users can invoke it directly. The rule group adds the label `bot:user_triggered:verified` and treats the bot like an unverified bot. 
  + **Developer platform** – The rule group verifies the bot, but developers use its platform for scripting. The rule group adds the label `bot:developer_platform:verified` and treats the bot like an unverified bot. 
+ **Since version** (signature table only) – The first static version of the rule group that adds the bot's `bot:name` label. Every later version also adds it. If your web ACL uses an earlier version, the rule group doesn't add the name label for that bot. For more information about choosing a version, see [Using versioned managed rule groups in AWS WAF](waf-managed-rule-groups-versioning.md). 

The directory doesn't list the signal labels, the `device_id` labels, or the `bot:vendor` and `bot:account` labels that the rule group adds for some WBA bots. For information about those labels, see [Bot Control labels](aws-managed-rule-groups-bot.md#aws-managed-rule-groups-bot-labels-rg). 

To see the labels that a specific version of the rule group adds, call [DescribeManagedRuleGroup](https://docs.aws.amazon.com/waf/latest/APIReference/API_DescribeManagedRuleGroup.html) and specify the version. 

If you need to request a new bot classification for Bot Control or require additional information not covered here, contact the [AWS Support Center](https://console.aws.amazon.com/support/home#/).