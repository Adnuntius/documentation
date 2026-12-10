---
description: >-
  A step-by-step guide to creating an advertiser in the new user interface,
  including the extra details needed for political advertisers.
---

# Setting Up an Advertiser

An **advertiser** is the client you run campaigns for. It sits at the top of the campaign structure. Each advertiser has **orders**, each order has **line items**, and each line item has **creatives**. So the advertiser is the first thing to set up before you can book a campaign.

## 1. Open the New Advertiser Dialog

In the **Advertising** module, go to **Advertisers** in the sidebar and click **New advertiser** at the top right. A dialog opens on top of the list.

<figure><img src="../../.gitbook/assets/advertiser-new-dialog.png" alt="The New advertiser dialog with empty fields and a warning that the advertiser needs a URL"><figcaption><p>The New advertiser dialog.</p></figcaption></figure>

Warnings at the top of the dialog list anything that is still missing. They disappear as you fill in the fields.

## 2. Fill In the Advertiser Details

<figure><img src="../../.gitbook/assets/advertiser-new-details.png" alt="The Advertiser details section filled in for Nordic Coffee Company"><figcaption><p>The advertiser details.</p></figcaption></figure>

| Field                | What to enter                                                                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Name                 | The name you know the advertiser by. This is the only field you must fill in.                                                                                           |
| Description          | Optional notes about the advertiser.                                                                                                                                     |
| Legal name           | The advertiser's registered company name, if it differs from the name.                                                                                                  |
| VAT ID               | The advertiser's VAT identification number.                                                                                                                              |
| Website              | The advertiser's website, starting with `https://`. Adnuntius warns you until a valid address is entered.                                                               |
| Team                 | The team the advertiser belongs to. The team decides which users can see the advertiser, and their roles decide whether they can change it. [Read more about teams.](../../adnuntius-advertising/admin-ui/users/users-teams-and-roles-1.md) |
| Default currency     | The currency this advertiser's campaigns use by default. Leave it as **Network default** to use your network's currency.                                                |
| Political advertiser | Turn on if the advertiser runs political ads. See [Political Advertisers](#political-advertisers) below.                                                                 |
| Labels               | Tags that group advertisers, for example by agency or industry. Type a label and press **Enter** to add it. Existing labels are suggested as you type. Labels can be used to filter reports. |

## 3. Add Contact Details

In the **Contact** section, add the person you deal with at the advertiser, with their email address and phone number.

<figure><img src="../../.gitbook/assets/advertiser-new-contact.png" alt="The Contact section with contact person, email and phone"><figcaption><p>The advertiser's contact person.</p></figcaption></figure>

## 4. Add Address and Billing Details (Optional)

Most advertisers don't need an address or billing contact, so these sections are hidden. Click **Advanced settings** below the Contact section to show them.

* **Address**: the advertiser's postal address.
* **Billing contact**: the person who receives invoices, and a **Billing ID**. Use the billing ID for the advertiser's customer number in your invoicing system, so the two can be matched.

<figure><img src="../../.gitbook/assets/advertiser-new-address.png" alt="The Address section with address lines, city, state or region, post code and country"><figcaption><p>The advertiser's address.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/advertiser-new-billing.png" alt="The Billing contact section with first name, surname, email, phone and billing ID"><figcaption><p>The billing contact.</p></figcaption></figure>

## 5. Create the Advertiser

Click **New advertiser** at the bottom of the dialog. The advertiser is created and its page opens.

To close the dialog without creating anything, click **Cancel**.

## Political Advertisers

If the advertiser will run political ads, turn on **Political advertiser**. Political ads must show who is behind them, so a political advertiser needs more details:

* **Entity type**: whether the advertiser is a public entity, a private entity, a political party or an individual.
* **Address** and **Billing contact** are shown straight away instead of under Advanced settings, because the transparency notice shown with each ad needs them.
* **Political budgets**: click **Add election** to declare the advertiser's budget for each election, and the topics its political line items book against.
* **Controlling and paying entities**: by default the advertiser is both the organisation that controls the ads and the one that pays for them. Turn either switch off to name a different organisation on the transparency notice.

<figure><img src="../../.gitbook/assets/advertiser-new-political.png" alt="The Advertiser details section with Political advertiser turned on and the Entity type field"><figcaption><p>A political advertiser has an entity type.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/advertiser-new-political-budgets.png" alt="The Political budgets section with an Add election button"><figcaption><p>Political budgets, one per election.</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/advertiser-new-political-entities.png" alt="The Controlling and paying entities section with two switches, both on"><figcaption><p>The controlling and paying entities.</p></figcaption></figure>

{% hint style="info" %}
Political advertising is subject to separate terms and may not be enabled for your account. Read [Political ads](../../political-ads/political-advertising.md) and [How to Book a Political Campaign](../../political-ads/how-to-book-a-political-campaign.md) for the full picture.
{% endhint %}

## After the Advertiser Is Created

The advertiser's page shows everything you entered in the **Advertiser details** card, with statistics for its campaigns next to it. A new advertiser is marked **No recent traffic** until its campaigns start delivering.

<figure><img src="../../.gitbook/assets/advertiser-page.png" alt="The page for Nordic Coffee Company with the Advertiser details card and the Statistics card"><figcaption><p>The new advertiser's page.</p></figcaption></figure>

To change the advertiser later, click **Edit** on the Advertiser details card, make your changes and click **Save changes** in the bar at the bottom of the screen. **Version history** at the top right shows every change made to the advertiser, and the archive button next to it archives the advertiser. See [Working with Lists and Detail Pages](../lists-and-detail-pages.md#detail-pages).

Further down the page, the **Orders**, **Line Items** and **Creatives** tabs list everything that belongs to the advertiser. To start booking a campaign, click **New order** here. The order is created for this advertiser.

<figure><img src="../../.gitbook/assets/advertiser-related.png" alt="The Orders, Line Items and Creatives tabs for the advertiser, with a New order button"><figcaption><p>The advertiser's orders, line items and creatives.</p></figcaption></figure>
