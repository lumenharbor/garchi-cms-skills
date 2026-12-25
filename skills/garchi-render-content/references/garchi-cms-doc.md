
# Overview

Garchi CMS is a cloud based headless CMS that allows you to manage content and data for your websites and applications. 


With Garchi CMS, you can:

- Build headless websites by creating reusable page templates and populating them with content.
- Manage data items like blog posts, products, menus etc. to use dynamically across your site.
- Build fast, scalable websites with Garchi—seamlessly integrate it into your existing or new stack.
- Use the Garchi CMS APIs or SDKs to manage content and data in your apps.


Our focus is giving you a way to manage your content while giving complete freedom to choose your own frameworks, databases and services. It complements your tech stack instead of replacing it.

Some examples of using GarchiCMS (Remember sky is the limit):

- Headless site with Nuxt/Next, Supabase and Garchi CMS.
- Mobile app with React Native, Firebase, and Garchi CMS for product content.
- Full stack app with Django/Laravel/Ruby on Rails, Postgres, and Garchi CMS for content.


Garchi CMS is not restricted to headless web pages. With [data items](https://garchi.co.uk/documentation/1.0/data-items/data-items), you can define products, blog posts, events, listings, documents, and other repeatable structured content that fits Garchi's content model.

To learn more about the API and how to pull in your data from Garchi CMS, you can read the [API documentation](https://garchi.co.uk/docs/v2).


# Content Heirarchy

In Garchi CMS, the content heirarchy is as follows: 
At the top level, you have **Spaces**. Each Space contains content in the form of **Pages** and  **Data Items**.

To make it more clear, Pages are used to manage content for your website while Data Items are used to manage structured data like products, blog posts, events etc. which can be used across your site.


# Spaces

Space allow you to organize your Garchi CMS data into separate work areas. For example, you might have one Space for your website content and another Space for your mobile app content. Each Space has its own set of Pages and Data Items. In major cases, Space uuid is used to manage content when making API calls or using the SDK.

# Pages

Pages are the building blocks of your website. They are made up of sections, which are created using section templates. You can create as many pages as you need in your Space, and each page can have its own unique content.

Each page maps to Page component in your codebase. Generally a dynamic route is preferred if the framework being used (Next, Nuxt etc.) supports it. Pages are fetched using the slug (eg: /about, /contact-us), space uid and mode (live,draft).

Any content change puts a page back into draft. `live` keeps serving the last published version until the draft is published, so an application rendering `live` never shows a half-finished edit — and equally does not show a change until it is published. Rendering `draft` needs the space's preview token. 

Page can be created using the [API](https://garchi.co.uk/docs/v2#headless-web-POSTapi-v2-space--uid--create_page), using the SDK or using the MCP tool create-page-tool.

## Assets

The Assets are the space's media library. Page sections use them through `media` props. User has to upload the asset to the Garchi CMS before using it in the page section or AI tools could use upload-asset-tool of Garchi MCP server.

Images pasted into a rich-text editor (a data item's description or a section's `richtext` prop) are uploaded as assets automatically: WebP, at most 2000 × 2000 pixels. The HTML links to them by URL; it never embeds base64 images.

When using Garchi Server MCP tools, add prop type of media so that it can support asset values.

User can upload assets using Garchi CMS dashboard by following the steps below:

1. Go to your Garchi CMS dashboard ---> Headless Web  ---> Assets in the sidebar.
2. Click the "Add new asset" button.
3. You can either upload a file from your computer or cloud resource.
4. To upload multiple files from your computer click on Upload file button. You can keep the name field blank in case if you are uploading multiple files otherwise for single file you can fill in the name field.
5. To upload a file from third party resource or cloud hosted resource click on Upload using external url button. Enter the url.
6. Click Save




## Section Template

Section templates are reusable page section components in Garchi CMS. They act as blueprints for sections on your pages.

To use a section template in your site, you need to have the corresponding component in your codebase. 
For example, a "Hero" template in Garchi CMS should have a <Hero /> (Hero.jsx/tsx, Hero.vue, Hero.blade.php etc) component in your app.

Section templates can also be created using the API, SDK or MCP tools.
When using API you need to pass the all section templates present in the space otherwise the ones not passed will be deleted.
The MCP tool handles this very well.

## Adding Template Props

Prop template allow you to pass dynamic data to your section templates. When creating section templates you can pass props which are used to manage dynamic content of a Section. 

Let's take an example of a React TeamCard component which has image, title and name

```jsx
// TeamCard.jsx
function TeamCard({image, title, name})
{
    return (
    <div className="css_classes">
        <img src={image} alt={name} />
        <h2>{name}</h2>
        <p>{title}</p>
    </div>
    )
}
```

The Section template named TeamCard needs to be created in Garchi CMS. In this case TeamCard template has prop template of three props. image of type media, title and name of type text.

Now TeamCard template can be used as a reusable section across page/s and the content for it can either be managed from Garchi CMS dashboard or by using MCP tool upsert-section-content-tool. 

Each section can also have nested sections, up to 5 levels deep. Each section's content is added individually using the MCP tool of upsert-section-content-tool.



# Data Items


Data items enables creating of reusable, dynamic content like blog posts, products, etc. to display on your site.

Unlike pages, data items are not mapped to a specific component in your codebase. You can use them in any component as functions and have the returned value rendered. For example, you can have a ProductCard component which takes in product data and renders it. The product data can be fetched from Garchi CMS using API or SDK as a data item and then passed to the ProductCard component.

Data item can be created using the API, SDK or using the MCP tool create-data-item-tool.


Each data item has one or many categories. Each data item has a base schema which includes the following fields:

1. Name - the item title
2. Slug - used in the item url and should be unique across the space. This can also be used as an identifier for the item while fetching it using API or SDK.
3. Categories - Assign to one or more categories
4. One Line description 
5. Detailed rich text description in HTML format


The base item schema also includes optional product fields for data items such as products. They are plain content fields, used as per your requirements; Garchi does not process payments, run a basket or checkout, manage orders, or update stock when something is purchased. The product fields include:

7. Stock
8. Price
9. Scratched price (for discount offers)
10. SKU

 


Data items written over MCP are drafts. The content API serves published items only, so a newly written item does not appear in an application until it is published: by a person in the Garchi dashboard, by an AI agent the space owner allows to publish, or automatically at the time set in its `scheduled_for_datetime`. An application listing items therefore only ever sees published ones.

`sku` is unique within the space, and `price` accepts decimal values.

You can extend the schema by adding **extra details** as custom key-value pairs.


## Extra details

The main purpose of data items is to create a dynamic data model. For eg. an Article (data item) could have author, published_date and other fields. These fields are termed as item meta. These can be added using API, SDK or MCP tool named create-meta-for-item-tool.


### Efficiently Accessing Item Meta

The Item API returns metadata in the item_meta array:

```json
{
    "data": [
{
"item_id": 26,
...
 "item_meta": [
          {
              "key" : "website",
              "value": "https://example.com",
              "type": "url"
          },
          {
              "key" : "linkedin",
              "value": "https://linkedin.com/in/example",
              "type": "url"
          },
     ],
}
]
}

```

To get a specific meta value, you need to find it by key:

```javascript
let website = item.item_meta.find(i => i.key == 'website').value
```

This works but can be slow for large metadata arrays. To make it efficient,
flatten the metadata into an object for direct key access:

```javascript
// Flatten array into object
const flattenedMeta = item.item_meta.reduce((obj, meta) => {
  obj[meta.key] = meta.value
  return obj
}, {})

// Now directly access keys
let website = flattenedMeta.website

// console.log(flattenedMeta)
//{website: "https://example.com", linkedin:"https://linkedin.com/in/example"}

```

The key names become properties for O(1) lookup instead of searching the array.

This preserves the original metadata structure while optimizing access.




## Data item images

Each data item can have one main image, generally used as a featured image, and up to 10 additional images.
Data item images are space assets: an item links to an image in the space's media library, so the same image can also be used on pages, and it is stored once.

In the dashboard, images are added on the item's page (**Add images**), by uploading a file or choosing one from the media library.

Over MCP, `set-data-item-images-tool` sets an item's images from the space's asset ids, and `generate-image-tool` (`image_for: data_item`) generates its main image. The create and update tools take no image argument.

The content API returns the image URLs on the item as before; your rendering code does not change.


## Items inside items

A data item can sit inside another data item of the same space: a variant inside its product, a lesson inside a module inside a course, a chapter inside a guide. Items nest up to three levels, and the items inside a parent keep the order set in the dashboard.

- Every item the API returns has `parent_id` (the item it is inside, or null) and `children_count` (how many published items are inside it).
- `GET /api/v2/space/{uid}/items/{item}/children` (SDK: `dataItem.getChildren`) returns the published items inside an item, in their order. The parent must be published too.
- Any item endpoint accepts `children=include` to return each item's published `children` in the same response, one level deep. Without it, only the count is returned.
- The query endpoint (SDK: `dataItem.query`) filters by `parent_id` (`eq`, `in`, or `not_exists` for top-level items only) and sorts by `position`.
- Creating or updating an item through the API, SDK or MCP takes `parent_id`; the item goes after the items already inside that parent. Deleting a parent keeps the items inside it, at the top level.

Use items inside items when each variant needs its own content, images, price or slug. For a simple choice of size or colour on one product, item options (below) are lighter.

## Item options (variants)

Sometimes an item has additional attributes. For example a T-Shirt might have size and colour options that your website or app lets a visitor choose. For such cases each item can have an options tree (attribute tree). This is separate from item meta and is designed to hold product attributes and variants. Options are added in the Garchi dashboard (Manage --> Add Options) and returned with the item by the Data Items API. Garchi stores and serves them; it does not add items to a basket or process the purchase.

You need to start by adding a main option which has sub options under it.

In our T-Shirt example, main options could Size, Colour.

Then you need to specify for a main option how many minimum sub options user can pick. This is useful for validating on the front end to make sure that the user picks right amount of minimum options.

We can now have S,M,L,XL,XXL as sub options for Size main option. If there is any additional price involved then you can add an additional price for each sub option. 

**Note**: Validation for things like minimum main option quantities and additional sub option pricing needs to be handled in your application code.

The item data provides the basic configuration, but your app code should validate quantities, calculate totals properly, prevent incorrect selections, etc. based on the item configuration.

For example, if a main option requires a minimum of 2 selections, your app would need to enforce that minimum when the visitor makes their choice. The item data provides the minimum quantity rule, but does not automatically enforce it.

Similarly, any additional pricing for sub options would need to be added up in your own application. The item data provides the pricing rules, but any totals need to be computed in code.



## Categories

Each data item needs to have one or more categories.

Categories are useful to club items together.

Categories can be managed using the API, SDK or using the MCP tools create-category-tool and update-category-tool.


# Good to know

- For data items, Garchi CMS supports built in vector stores for semantic search. For this user needs to provide their provider API key in the Garchi CMS dashboard. Currently we support OpenAI and Voyage. Once the vector store is set up, you can use the semantic search API to get relevant items based on a search query.

- OpenAPI specification for Garchi CMS can be found at [https://garchi.co.uk/docs/v2.openapi](https://garchi.co.uk/docs/v2.openapi)

- Garchi CMS has SDKs for Node and PHP. It has starter kits for Next, Nuxt and Laravel. Starter kits can be installed using the command `npx @lumenharbor/garchi-starter-kit@0.1.3 -k next`, replacing next with nuxt or laravel as per your requirements. For a fresh project on one of those frameworks a starter kit is recommended. Starter kits use Tailwind CSS for styling and have example components to render pages. Starter kits come with respective SDKs and .env files. Any other framework integrates through the SDKs or the REST API instead.



