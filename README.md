

# `flutterflow-shopify-dynamic-variant-selector`

> A production-ready architecture for connecting FlutterFlow with the Shopify Storefront API (GraphQL). Features dynamic multi-variant matching (Color/Size ChoiceChips), conditional option rendering for single/multi-variant catalogs, auto-resetting image carousels via widget identity keys, and dynamic checkout fallback logic.

---

## 1. Shopify Storefront GraphQL Setup

### Request Configuration

* **Endpoint:** `https://<YOUR_STORE_DOMAIN>[.myshopify.com/api/2024-01/graphql.json](https://.myshopify.com/api/2024-01/graphql.json)`
* **Method:** `POST`
* **Headers:**
* `Content-Type`: `application/json`
* `X-Shopify-Storefront-Access-Token`: `<YOUR_STOREFRONT_PUBLIC_ACCESS_TOKEN>`



### GraphQL Query

```graphql
query getProductDetails($productId: ID!) {
  product(id: $productId) {
    id
    title
    description
    options {
      name
      values
    }
    images(first: 20) {
      edges {
        node {
          url
        }
      }
    }
    variants(first: 50) {
      edges {
        node {
          id
          title
          availableForSale
          price {
            amount
            currencyCode
          }
          selectedOptions {
            name
            value
          }
          image {
            url
          }
        }
      }
    }
  }
}

```

### Response JSON Paths

| Path Name | JSON Path Expression | Return Type |
| --- | --- | --- |
| `variantsList` | `$.data.product.variants.edges[*].node` | `List<JSON>` |
| `productImages` | `$.data.product.images.edges[*].node.url` | `List<String>` |
| `colorValues` | `$.data.product.options[?(@.name=='Color')].values[*]` | `List<String>` |
| `sizeValues` | `$.data.product.options[?(@.name=='Size')].values[*]` | `List<String>` |
| `defaultVariantId` | `$.data.product.variants.edges[0].node.id` | `String` |
| `defaultPrice` | `$.data.product.variants.edges[0].node.price.amount` | `String` |
| `defaultImage` | `$.data.product.variants.edges[0].node.image.url` | `String` |

---

## 2. Custom Code

### Custom Action: `findActiveVariant`

* **Return Type:** `JSON`
* **Arguments:**
* `variants` (`List<JSON>`)
* `selectedColor` (`String`, Nullable)
* `selectedSize` (`String`, Nullable)



```dart
import 'package:flutter/material.dart';

Future<dynamic> findActiveVariant(
  List<dynamic>? variants,
  String? selectedColor,
  String? selectedSize,
) async {
  if (variants == null || variants.isEmpty) return null;
  if (variants.length == 1) return variants.first;

  // Derive fallbacks if a parameter is unselected
  String? targetColor = (selectedColor != null && selectedColor.isNotEmpty)
      ? selectedColor
      : (variants.first['selectedOptions'] as List?)
          ?.firstWhere((opt) => opt['name'] == 'Color', orElse: () => null)?['value'];

  String? targetSize = (selectedSize != null && selectedSize.isNotEmpty)
      ? selectedSize
      : (variants.first['selectedOptions'] as List?)
          ?.firstWhere((opt) => opt['name'] == 'Size', orElse: () => null)?['value'];

  for (var variant in variants) {
    List<dynamic> options = variant['selectedOptions'] ?? [];

    bool matchesColor = targetColor == null ||
        options.any((opt) => opt['name'] == 'Color' && opt['value'] == targetColor);

    bool matchesSize = targetSize == null ||
        options.any((opt) => opt['name'] == 'Size' && opt['value'] == targetSize);

    if (matchesColor && matchesSize) {
      return variant;
    }
  }

  return variants.first;
}

```

### Custom Function: `getDisplayImages`

* **Return Type:** `List<String>` (Choose ImagePath insted of string in type)
* **Arguments:**
* `allImages` (`List<String>`, Nullable)
* `selectedImageUrl` (`String`, Nullable)



```dart
List<String> getDisplayImages(
  List<String>? allImages,
  String? selectedImageUrl,
) {
  if (selectedImageUrl != null && selectedImageUrl.isNotEmpty) {
    List<String> images = [selectedImageUrl];
    if (allImages != null) {
      images.addAll(allImages.where((url) => url != selectedImageUrl));
    }
    return images;
  }
  return allImages ?? [];
}

```

---

## 3. FlutterFlow Page Configuration

### Page States (Nullable Defaults)

* `selectedVariantId` (`String`)
* `selectedColor` (`String`)
* `selectedSize` (`String`)
* `selectedPrice` (`String`)
* `selectedImageUrl` (`String`)
* `selectedQuantity` (`Integer`, Default: `1`)

### Page Backend Query

* Add **Backend Query** → **API Call** → `getProductDetails` passing the required `productId`.

---

## 4. UI Widgets & Interactions

**1. Auto-Resetting Product Image PageView:**

* **Value Key:** Set from variable → `Page State.selectedVariantId` *(Forces total widget teardown and mount to reset viewport to Index 0).*
* **Dynamic Children:**
* **Source:** Custom Function `getDisplayImages(productImages, Page State.selectedImageUrl)`
* **Item Variable:** `imageItem`


* **Image Widget:** Set Image Path to `imageItem`.

**2. Price Text Widget:**

* **Text Variable:** Conditional Value:
* **IF:** `Page State.selectedPrice` is set and not empty → `"₹ " + Page State.selectedPrice`
* **ELSE:** `"₹ " + defaultPrice`



**3. Color ChoiceChips:**

* **Define Options:** `colorValues`
* **Initial Option:** `colorValues` → Item at Index `0`
* **Properties:** `Require Selection: ON`, `Allow Multiselect: OFF`
* **Conditional Visibility:** `colorValues` → Number of Items `> 0`
* **On Selected Actions:**
1. Call Custom Action `findActiveVariant(variantsList, ChoiceChips Value, Page State.selectedSize)` → Output: `matchedVariant`
2. Update Page State (Rebuild Page):
* `selectedColor` = `Widget State -> ChoiceChips Value`
* `selectedVariantId` = `matchedVariant` → `$.id`
* `selectedPrice` = `matchedVariant` → `$.price.amount`
* `selectedImageUrl` = `matchedVariant` → `$.image.url`





**4. Size ChoiceChips:**

* **Define Options:** `sizeValues`
* **Initial Option:** `sizeValues` → Item at Index `0`
* **Properties:** `Require Selection: ON`, `Allow Multiselect: OFF`
* **Conditional Visibility:** `sizeValues` → Number of Items `> 0`
* **On Selected Actions:**
1. Call Custom Action `findActiveVariant(variantsList, Page State.selectedColor, ChoiceChips Value)` → Output: `matchedVariant`
2. Update Page State (Rebuild Page):
* `selectedSize` = `Widget State -> ChoiceChips Value`
* `selectedVariantId` = `matchedVariant` → `$.id`
* `selectedPrice` = `matchedVariant` → `$.price.amount`
* `selectedImageUrl` = `matchedVariant` → `$.image.url`





**5. Buy Now / Checkout Trigger:**

* **Action:** Call `cartCreate` / `createCheckout` API
* **Parameter `variantId`:** Conditional Value:
* **IF:** `Page State.selectedVariantId` is set and not empty → `Page State.selectedVariantId`
* **ELSE:** `defaultVariantId`


* **Parameter `quantity`:** `Page State.selectedQuantity`
* **Next Action:** Launch URL → API Response → `checkoutUrl`

---

