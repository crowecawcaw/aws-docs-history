

# Testing Content Moderation version 7 and transforming the API response

Rekognition updated the machine learning model for the image video components of Content Moderation label detection feature from version 6.1 to 7. This update enhanced overall accuracy, and introduced several new categories along with modifying others.

If you are a current video user of version 6.1, we recommend you to take the following actions to seamlessly transition to version 7: 

1.  Download and use an AWS private SDK (see the [AWS SDK and Usage Guide for Content Moderation version 7](moderation-labels-update-sdk.md)) to call the StartContentModeration API. 

1. Review the updated list of labels and confidence scores returned in the API response or console. Adjust your application post-processing logic accordingly if necessary. 

1.  Your account will remain on version 6.1 until May 13, 2024. If you wish to use version 6.1 beyond May 13, 2024, contact the [AWS Support team](https://aws.amazon.com/support) by April 30, 2024 to request for an extension. We can extend your account to remain on version 6.1 until June 10, 2024. If we do not hear from you by April 30, 2024, your account will be automatically migrated to version 7.0 starting May 13, 2024. 

## Label mappings for Versions 6.1 to 7
<a name="moderation-labels-transform-schema"></a>

Content moderation version 7 added new label categories and modified previously existing label names. Reference the taxonomy table found at [Label Categories](moderation-api.md#moderation-api-categories) when deciding how to map 6.1 labels to 7 labels.

Some example label mappings are found in the following section. We recommend you review these mappings and the label definitions before making the necessary updates based on your application’s post-processing logic.

**L1 Mapping Schema**

If you use post-processing logic which filters only on the top-level category (L1) (such as `Explicit Nudity`, `Suggestive`, `Violence` etc), refer to the table below to update your code.


<table>
<tbody>
  <tr><th>V6.1 L1</th><th>V7 L1</th></tr>
  <tr><td>Explicit Nudity</td><td>Explicit</td></tr>
  <tr><td rowspan="2">Suggestive</td><td>Non-Explicit Nudity of Intimate parts and Kissing</td></tr>
  <tr><td>Swimwear or Underwear</td></tr>
  <tr><td>Violence</td><td>Violence</td></tr>
  <tr><td>Visually Disturbing</td><td>Visually Disturbing</td></tr>
  <tr><td>Rude Gestures</td><td>Rude Gestures</td></tr>
  <tr><td>Drugs</td><td>Drugs &amp; Tobacco</td></tr>
  <tr><td>Tobacco</td><td>Drugs &amp; Tobacco</td></tr>
  <tr><td>Alcohol</td><td>Alcohol</td></tr>
  <tr><td>Gambling</td><td>Gambling</td></tr>
  <tr><td>Hate Symbols</td><td>Hate Symbols</td></tr>
</tbody>
</table>


**L2 Mapping Schema**

If you use post-processing logic that filters on both L1 and L2 categories (such as `Explicit Nudity / Nudity, Suggestive / Female Swimwear Or Underwear`, `Violence / Weapon Violence` etc.), refer to the table below to update your code.


<table>
<tbody>
  <tr><th>V6.1 L1</th><th>V6.1 L2</th><th>V7 L1</th><th>V7 L2</th><th>V7 L3</th><th>V7 ContentTypes</th></tr>
  <tr><td rowspan="7">Explicit Nudity</td><td>Nudity</td><td>Explicit</td><td>Explicit Nudity</td><td>Exposed Female Nipple <br />Exposed Buttocks or Anus</td></tr>
  <tr><td>Graphic Male Nudity</td><td>Explicit</td><td>Explicit Nudity</td><td>Exposed Male Genitalia</td></tr>
  <tr><td>Graphic Female Nudity</td><td>Explicit</td><td>Explicit Nudity</td><td>Exposed Female Genitalia</td></tr>
  <tr><td>Sexual Activity</td><td>Explicit</td><td>Explicit Sexual Activity</td><td></td><td></td></tr>
  <tr><td>Illustrated Explicit Nudity</td><td>Explicit</td><td>Explicit Nudity</td><td></td><td>Map to "Animated" and "Illustrated"</td></tr>
  <tr><td>Illustrated Explicit Nudity</td><td>Explicit</td><td>Explicit Sexual Activity</td><td></td><td>Map to "Animated" and "Illustrated"</td></tr>
  <tr><td>Adult Toys</td><td>Explicit</td><td>Sex Toys</td><td></td></tr>
  <tr><td rowspan="7">Suggestive</td><td>Female Swimwear Or Underwear</td><td>Swimwear or Underwear</td><td>Female Swimwear or Underwear</td><td></td></tr>
  <tr><td>Male Swimwear Or Underwear</td><td>Swimwear or Underwear</td><td>Male Swimwear or Underwear</td><td></td></tr>
  <tr><td>Partial Nudity</td><td>Non-Explicit Nudity of Intimate parts and Kissing</td><td>Non-Explicit Nudity</td><td>Implied Nudity</td></tr>
  <tr><td>Barechested Male</td><td>Non-Explicit Nudity of Intimate parts and Kissing</td><td>Non-Explicit Nudity</td><td>Exposed Male Nipple</td></tr>
  <tr><td rowspan="2">Revealing Clothes</td><td>Non-Explicit Nudity of Intimate parts and Kissing</td><td>Non-Explicit Nudity</td><td></td></tr>
  <tr><td>Non-Explicit Nudity of Intimate parts and Kissing</td><td>Obstructed Intimate Parts</td><td></td></tr>
  <tr><td>Sexual Situations</td><td>Non-Explicit Nudity of Intimate parts and Kissing</td><td>Kissing on the Lips</td><td></td></tr>
  <tr><td rowspan="5">Violence</td><td>Graphic Violence Or Gore</td><td>Violence</td><td>Graphic Violence</td><td>Blood &amp; Gore</td></tr>
  <tr><td>Physical Violence</td><td>Violence</td><td>Graphic Violence</td><td>Physical Violence</td></tr>
  <tr><td>Weapon Violence</td><td>Violence</td><td>Graphic Violence</td><td>Weapon Violence</td></tr>
  <tr><td>Weapons</td><td>Violence</td><td>Weapons</td><td></td></tr>
  <tr><td>Self Injury</td><td>Violence</td><td>Graphic Violence</td><td>Self-Harm</td></tr>
  <tr><td rowspan="5">Visually Disturbing</td><td>Emaciated Bodies</td><td>Visually Disturbing</td><td>Death and Emaciation</td><td>Emaciated Bodies</td></tr>
  <tr><td>Corpses</td><td>Visually Disturbing</td><td>Death and Emaciation</td><td>Corpses</td></tr>
  <tr><td>Hanging</td><td>Visually Disturbing</td><td>Death and Emaciation</td><td>Corpses</td></tr>
  <tr><td>Air Crash</td><td>Visually Disturbing</td><td>Crashes</td><td>Air Crash</td></tr>
  <tr><td>Explosions And Blasts</td><td>Violence</td><td>Graphic Violence</td><td>Explosions and Blasts</td></tr>
  <tr><td>Rude Gestures</td><td>Middle Finger</td><td>Rude Gestures</td><td>Middle Finger</td><td></td></tr>
  <tr><td rowspan="4">Drugs</td><td>Drug Products</td><td>Drugs &amp; Tobacco</td><td>Products</td><td></td></tr>
  <tr><td>Drug Use</td><td>Drugs &amp; Tobacco</td><td>Drugs &amp; Tobacco Paraphernalia &amp; Use</td><td></td></tr>
  <tr><td>Pills</td><td>Drugs &amp; Tobacco</td><td>Products</td><td>Pills</td></tr>
  <tr><td>Drug Paraphernalia</td><td>Drugs &amp; Tobacco</td><td>Drugs &amp; Tobacco Paraphernalia &amp; Use</td><td></td></tr>
  <tr><td rowspan="2">Tobacco</td><td>Tobacco Products</td><td>Drugs &amp; Tobacco</td><td>Products</td><td></td></tr>
  <tr><td>Smoking</td><td>Drugs &amp; Tobacco</td><td>Drugs &amp; Tobacco Paraphernalia &amp; Use</td><td>Smoking</td></tr>
  <tr><td rowspan="2">Alcohol</td><td>Drinking</td><td>Alcohol</td><td>Alcohol Use</td><td>Drinking</td></tr>
  <tr><td>Alcoholic Beverages</td><td>Alcohol</td><td>Alcoholic Beverages</td><td></td></tr>
  <tr><td>Gambling</td><td>Gambling</td><td>Gambling</td><td></td><td></td></tr>
  <tr><td rowspan="3">Hate Symbols</td><td>Nazi Party</td><td>Hate Symbols</td><td>Nazi Party</td><td></td></tr>
  <tr><td>White Supremacy</td><td>Hate Symbols</td><td>White Supremacy</td><td></td></tr>
  <tr><td>Extremist</td><td>Hate Symbols</td><td>Extremist</td><td></td></tr>
</tbody>
</table>
