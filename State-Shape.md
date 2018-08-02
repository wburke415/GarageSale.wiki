```javascript
{
  entities: {
    users: {
      id: 1,
      username: wburke,
      email: whitmanburke@gmail.com,
      business: false,
    },
    products: {
      id: 1,
      seller_id: 1,
      title: 'title of item',
      subtitle: 'subtitle of item',
      sku: '1690001',
      condition: 'Very Good',
      conditionDescription: 'description of condition',
      auction: true,
      duration: '06:13:29',
      startingPrice: 17.26,
      binPrice: 24.99,
      reservePrice: null,
      taxes: 0.08,
      quantity: 1,
      private: false,
      category: 4,
      paymentPolicy: 'PayBuddy',
      shippingPolicy: 'APS',
      itemLocation: '94121',
      allowReturns: true,
      daysToReturn: 14
    },
    images: {
      id: 1,
      itemId: 1,
      imageUrl: '/images/1'
    },
    messages: {
      id: 1,
      senderId: 1,
      receiverId: 2,
      title: 'title of message',
      body: 'body of message'
    },
    feedback: {
      id: 1,
      userId: 1,
      itemId: 1,
      buyer: false,
      rating: 4,
      comment: 'feedback comment'
    },
    completedSales: {
      id: 1,
      itemId: 1,
      buyerId: 1,
      sellerId: 2
    },
    watchedItems: {
      id: 1,
      itemId: 1,
      watcherId: 2
    },
    categories: {
      id: 1,
      categoryId: 2,
      parentCategoryId: 1
    }
  }
}
```