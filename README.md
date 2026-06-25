[Google Ads AI Writer](https://apify.com/onescales/google-ads-ai-writer?fpr=data)

An intelligent Apify Actor that generates professional Google Ads copy using AI. Simply put it's a Google ads generator that helps you save time and come up with great ad copy for your Google ads campaigns for Search, Performance Max, Shopping and The Content Network.

[Video](https://www.youtube.com/embed/NAaNJGsQf-A?enablejsapi=1&rel=0)

## Features

- **AI-Powered Copy Generation**: Creates professional Google Ads copy tailored to your business
- **Multiple Ad Variations**: Generate 20 or 40 unique ad variations in a single run
- **Google Ads Compliant**: All generated content respects character limits:

- Headlines: 20-30 characters
- Long Headlines: 70-90 characters
- Descriptions: 70-90 characters
- **Multi-Language Support**: Generate ads in any language
- **Bulk Generation**: Perfect for agencies managing multiple campaigns
- **Pay-Per-Event Pricing**: Cost-effective pricing at $4 per generation

## Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `businessName` | string | Yes | The name of your business |
| `businessDescription` | string | Yes | Detailed description of your business |
| `businessSellingPoints` | string | Yes | Unique features and selling points |
| `searchTerms` | string | Yes | Keywords, products, or services to include |
| `language` | string | Yes | Language for the ad copy (default: English) |
| `numberOfResults` | string | Yes | Number of results to generate ("20" or "40") |

## Example Usage

### Input Example (UI)

```
{
    "businessName": "My Business Inc",
    "businessDescription": "My Business Inc. is a dynamic, customer-focused apparel company specializing in high-quality, custom-designed t-shirts. Founded in 2023, our mission is to provide stylish, comfortable, and affordable clothing that allows individuals to express their unique personalities and passions. Based in Austin, Texas, we cater to a diverse audience, from casual wear enthusiasts to businesses seeking branded merchandise. Our t-shirts are made from eco-friendly materials, ensuring sustainability without compromising on comfort or durability. My Business Inc. operates both an online store and a small retail location, offering personalized designs, fast shipping, and exceptional customer service.",
    "businessSellingPoints": "Customizable Designs: Customers can create their own t-shirt designs using our user-friendly online design tool or choose from a wide range of pre-made, trendy graphics.\nEco-Friendly Materials: All t-shirts are made from 100% organic cotton or recycled polyester blends, reducing environmental impact.\nAffordable Pricing: Competitive pricing with bulk discounts for businesses, teams, or events.\nFast Turnaround: Orders are processed and shipped within 2-3 business days, with expedited options available.\nHigh-Quality Printing: Advanced direct-to-garment (DTG) printing technology ensures vibrant, long-lasting designs.\nWide Variety: Available in multiple styles (crew neck, V-neck, long-sleeve) and sizes (XS-5XL) to suit all preferences.\nLocal and Global Reach: Free shipping on orders over $50 in the U.S. and international shipping options.\nSatisfaction Guarantee: 30-day return policy with free exchanges for defective or incorrect orders.",
    "searchTerms": "Custom t-shirts\nEco-friendly apparel\nPersonalized t-shirts\nOrganic cotton t-shirts\nGraphic tees\nBulk t-shirt printing",
    "language": "English",
    "numberOfResults": "20"
}
```

## Output Example

The actor generates a dataset with the following structure:

```
[
    {
        "headlines": "Custom T-Shirts Austin",
        "longHeadlines": "Design Your Own Custom T-Shirts - Eco-Friendly & Fast Shipping",
        "descriptions": "Create unique custom tees with organic materials. Free shipping over $50!"
    },
    {
        "headlines": "Eco-Friendly Tees",
        "longHeadlines": "Sustainable Custom T-Shirts - 100% Organic Cotton Available",
        "descriptions": "Premium eco-friendly t-shirts with custom designs. 30-day guarantee!"
    },
    {
        "headlines": "Bulk T-Shirt Printing",
        "longHeadlines": "Professional Bulk T-Shirt Printing - Great Discounts for Teams",
        "descriptions": "High-quality bulk printing for businesses & events. Fast 2-3 day turnaround!"
    },
    {
        "headlines": "Personalized Apparel",
        "longHeadlines": "Express Yourself with Personalized T-Shirts - All Sizes Available",
        "descriptions": "XS-5XL sizes available. Design your perfect tee with our online tool!"
    },
    {
        "headlines": "Organic Cotton Shirts",
        "longHeadlines": "Premium Organic Cotton T-Shirts - Comfortable & Sustainable",
        "descriptions": "100% organic cotton tees with vibrant DTG printing. Order today!"
    }
    // ... (15 more variations for a total of 20)
]
```

## Pricing

- **Pay-Per-Event Model**: $4 per generation
- **No monthly fees or subscriptions required**

## Disclaimer

1. To get better results, you should provide more detailed and exact information about your business.
2. By using this actor, you agree to use this actor and output as a reference for creating google ads. Always verify the output, change to your needs, and have a human review and make changes before using in Google ads or any other platform.

## Additional Notes

1. Note that due to how AI works, we may add a few additional results to make sure that you get the number you wanted or more (at same cost)

## Support

Have Questions or Need Additional Features?
We’re here to support you! Whether you need help with setup, have questions about interpreting results, or want to request additional features for the Website Speed Checker, we’ve got you covered. Contact Us Just fill out the form at [https://docs.google.com/forms/d/e/1FAIpQLSfsKyzZ3nRED7mML47I4LAfNh_mBwkuFMp1FgYYJ4AkDRgaRw/viewform?usp=dialog](https://docs.google.com/forms/d/e/1FAIpQLSfsKyzZ3nRED7mML47I4LAfNh_mBwkuFMp1FgYYJ4AkDRgaRw/viewform?usp=dialog), and we’ll try our best to help as quickly as possible.