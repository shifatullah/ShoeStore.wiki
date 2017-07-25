**Common (shared by all bounded contexts)**

	AuditInfo  (value object)
		CreationOn
		CreatedBy
		ModifiedOn
		ModifiedBy
		DeletedOn
		DeletedBy
		
	AddressInfo (value object)
		AddressLine1
		AddressLine2
		Suburb
		State
		PostCode

**Products Bounded Context (internal/private)**

	Asset (asset aggregate root - TPT inheritance strategy)
		Id
		Name
		AuditInfo
	
	ImageAsset (asset aggregate)
		AssetId
		Size (Small 100 x 100, Medium 640 x 640, Large 800 x 800)
		
	VideoAsset (asset aggregate)
		AssetId
	
	Catalogue  (catalogue aggregate root)
		Id
		Name
		State (Draft/Published)
		PublishedOn
		AuditInfo
		
	Category (category aggregate root)
		Id (hierarchicalid datatype)
		Name (unique under parent category)
		Slug
		ParentCategoryId (hierarchicalid datatype)
		Rank
		AuditInfo
		
	Product (product aggregate root)
		Id
		Name
		Code
		Rank
		ShortDescription
		LongDescription
		Cost
		Stock
		CategoryId (hierarchicalid datatype)
		AuditInfo
	
	CatalogueProduct (catalogue aggregate)
		CatalogueId
		ProductId
		AuditInfo
	
	ProductPrice (product aggregate)
		Id
		ProductId
		Price
		StartDate
		EndDate
	
	ProductAsset (product aggregate)
		Id
		Name
		ProductId
		Type (Thumbnail, Product Page, Zoom)
		AssetId
		AuditInfo
		
**Listing Bounded Context (public)**
		
	CategoryListing
		Id (hierarchicalid datatype)
		ParentCategoryListingId
		CategoryData (json datatype)
		
	ProductListing
		Id
		ProductData (json datatype)
		Code (virtual column)
		CategoryId (virtual column)
		
**Basket Bounded Context (public)**

	Session (session aggregate root)
		Id
		UserIP
		UserAgent
		BasketId
		AuditInfo
	
	Basket (basket aggregate root)
		Id
		FirstName
		LastName
		MobileNumber
		PhoneNumber
		EmailAddress
		BillingAddressInfo
		ShippingAddressInfo
		ShippingTotal
		TaxTotal
		SubTotal
		OrderTotal
		Status (Created/ProductSelected/Booked/Shipped)
		AuditInfo
		
	BasketItem (basket aggregate)
		Id
		BasketId
		ProductCode
		Cost
		Price
		Quantity
		TotalPrice
		AuditInfo