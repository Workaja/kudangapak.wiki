Basically this one using node.js technology, so based on it you must have node.js installed on your system.
On my environment, the version used is: v8.12.0

If you don't understand how to get node.js, please open your web browser tab and type google.com. Whilst you had google open, search by keyword node.js (I bet you already know what to do).

By clone or fork this repo, it mean to you to understand. I've create this tool for learning purpose, the function should be partially works and for this pushed repo mean to be show off purpose. Haa!!

After cloning to your environment, just call node index and it will run a listener service on port 3000 (the usual node.js port), open your web browser or you can use postman or fetch by command line this url, domain/search/slug

# domain/search/slug
Whilst your domain should be like localhost or 192.168.0.1 or whatever is it, the search is fixed and slug is what you want to search a.k.a the keyword. The keyword will be sent to BL omniscience, and wait for return and converted into json like this:

> {
>   data: 
>     {
>       product: 
>         {
>           id: 2152600794, 
>           type: 'Product', 
>           name: 'Original Baterai Macbook....', 
>           url: 'https://...', 
>           image: 
>             {
>               small: 'https://...', 
>               big: 'https://...'
>             }, 
>           status: 'Baru', 
>           meta: 
>             {
>               is_installment: true, 
>               is_discounted: false, 
>               price: 900000, 
>               currency: 'Rp', 
>               aggregate: null
>             }, 
>           api: 
>             {
>               product_detail: 'https://notworkingatmoment', 
>               user_detail: 'https://notworkingatmoment'
>             }, 
>           seller: 
>             {
>               name: 'toko baterai bdg', 
>               fromcity: 'Bandung', 
>               ranking: 'BL User', 
>               statistic: null, 
>               url: 'https://...'
>             }
>         }
>      }, 
>   pagination: 
>     {
>       previous: null, 
>       next: 'https://apicallfornextpage', 
>       current: '1', 
>       data_on_page: 50, 
>       original_url: 'https://...'
>     }
> }

## Details of result
### data
is each product data details consist of product details such as name, url, images, pricing meta and seller of the products; which the details are:
- product.id = product id that came from bukalapak database
- product.type = because it omniscience data from search of product, it return the type of product that trying to sell
- product.name = the name of product
- product.url = the original url on bukalapak
- product.image = given image of bukalapak product, one is small size and the other is medium sized
- product.status = it between Baru and Bekas
- product.meta.is_installment = true if product can be pay on installment
- product.meta.is_discounted = true if product price is already set with discount
- product.meta.price = is final price, whether it discounted or not
- product.meta.currency = is price currency
- product.meta.aggregate = is responses of finished customer of the seller of product, this one reviews counter
- product.api = not working at moment
- product.seller.name = seller name in string
- product.seller.fromcity = seller location
- product.seller.ranking = determine the rank of seller
- product.seller.statistic = is feedback counter of seller
- product.seller.url = is seller url on bukalapak

### pagination
is giving pagination info, like:
- previous and next api url
- current page of search result
- total data inside of result page
- and original url if you used on bukalapak
