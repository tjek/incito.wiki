Incito supports the following different types of offerings:

# Single Product Offering
<img src="https://s3.eu-west-1.amazonaws.com/sgn-prd-bumblebee/uploads/x_AmRYp3G3YJb8cTrTIFv" width="500">

A single product offering is composed of one product only. Therefore, the offers `title`, `description`, `price` etc. are all identical to the individual product.

### **Special requirements**<br>
* There are no special data requirements for this type of offering.


# Multi-Product Offering
<img src="https://s3.eu-west-1.amazonaws.com/sgn-prd-bumblebee/uploads/ikJs_odwVCdtU-6Hx8ZtM" width="500">

Multi-product offerings are composed of several products that are grouped by a shared `group_id`. As the offer represents multiple products, the title, description, price etc. are combined and represent all items in the offer. Therefore, typical multi-product offering contain price ranges and multiple product images.

### **Special reqirements**<br>
* `group_id`: Multi-product offerings require the presence of a unique `group_id` on each product within the offering.

# Product-Variation Offering
<img src="https://s3.eu-west-1.amazonaws.com/sgn-prd-bumblebee/uploads/sbvLGSW3pcr347a4RXaw6" width="500">

### **Minimum reqirements**
* `group_id`: Product-variation offerings require the presence of a unique `group_id` on each product within the offering.
* `is_variant`: Every variant within the offer needs a boolean value indicating that it's a variation product.
* `color`, `size`, etc: Every product in a variation offering needs to contain information about the specific feature in which it varies from the other (if exists the main item) products.

NOTE: If all products within a variant offer are marked as is_variant, Incito will show all products as they appear equally important, whereas Incito will only show the main item if 4 out of 5 items are marked as is_variant, indicating that they are a variation of the 5th product.

### Best practices
* **Don't mix up** _group_id_ **and** _id_ **attributes**. Use the _id_ attribute to uniquely identify a single product, and use _group_id_ to group together several products as a group.
* **Don't submit** _is_variant_ **if your product is not a variant**. If your product is similar to other products, but not specifically a variant, don't submit _is_variant_. Some examples of products that are not variants include assorted items (a suit consisting of a jacket and pants) or any other set of dissimilar items that are sold together (a set of bath accessories).
* **Don't use** _is_variant_ **for unsupported variants**. If your product varies by an unsupported attribute (such as car make and model), or if your product is a build-to-order custom good with a larger number of variants (more than 30), then don't use _is_variant_ to indicate your variants.

#### Supported variant attributes
* color
* gender
* size
* size_system
* material


### **Example**:
```Javascript
items: [
    {
       id: 'AB23C',
       title: 'Galaxy S20 FE',
       color: 'Black',
       group_id: '447BDG',
       is_variant: true
    },
    {
       id: 'AB23D',
       title: 'Galaxy S20 FE',
       color: 'Red',
       group_id: '447BDG',
       is_variant: true
    }
]
```

# Bundle Offering

# Collection Offering
<img src="https://s3.eu-west-1.amazonaws.com/sgn-prd-bumblebee/uploads/8mRRs2nJHoI9VJ8rTvp2c" width="500">

Support coming soon...