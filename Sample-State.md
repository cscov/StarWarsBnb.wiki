[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

```js {
      entities: {
        users: {
          1: {
            id: 1,
            firstName: "Luke",
            avatar: "imgURLt4t4",
            superhost: false,
            phoneNumber: "(123) 456-7890"
          }
          2: {
            id: 2,
            firstName: "Leia",
            avatar: "imgURLkjd4",
            superhost: false,
            phoneNumber: "(123) 456-7890"
          }
          3: {
            id: 3,
            firstName: "Obi-wan",
            avatar: "imgURLdkh1",
            superhost: false,
            phoneNumber: "(123) 456-7890"
          }
        }
        spots: {
          1: {
            id: 1,
            hostId: 1,
            rentalType: "entire house",
            planet: "Tatooine",
            title: "Cozy dwelling with scenic views",
            numGuests: 3,
            numBedrooms: 2,
            numBaths: 2,
            numBeds: 2
            dailyRate: 100,
            description: "Some people may call Tatooine desolate, but we like to say that it's a haven for those who are looking to disappear.",
            basicAmenityCategory: true,
            wifi: true,
            indoorFireplace: false,
            TV: true,
            iron: false
            essentials: true,
            heating: false,
            airConditioning: true,
            hotWater: true,
            facilitiesAmenityCategory: true,
            parking: true,
            hotTub: false,
            diningAmenityCategory: true,
            kitchen: true,
            guestAccessAmenityCategory: true,
            lockbox: true,
            bedBathAmenityCategory: true,
            hangers: true,
            hairDryer: false,
            shampoo: true,
            safetyAmenityCategory: true,
            fireExtinguisher: false,
            carbonMonoxideDetector: true,
            smokeDetector: true,
            firstAidKit: true,
            notIncludedAmenityCategory: true,
            washer: false,
            privateEntrance: true,
            sleepingArrangements: 1 queen bed, 1 twin bed,
            houseRules: "no parties or events, no smoking, quiet hours start at 10PM",
            cancellation_policy: "Moderate: Cancel up to 5 days before check in and get a full refund (minus service fees). Cancel within 5 days of your trip and the first night is non-refundable, but 50% of the cost for the remaining nights will be refunded. Service fees are refunded when cancellation happens before check in and within 48 hours of booking.",
            gettingAround: "We usually hitch up one of the banthas, or take but there is room to park your cruiser if you have one."
            address: "1 Sarlacc Lane, Mos Eisley, Tatooine",
            directions: "Head west from the Mos Eisley space port, and you will eventually run into our property.",
            houseManual: "Please just do your dishes and take your shoes off in the house.",
            lockInstructions: "The door code is 1234.",
            numReviews: 77
          }
        },
        spot_photos: {
          1: {
            id: 1,
            photoId: 1,
            spotId: 1
          }
        },
        photos: {
          1: {
            id: 1,
            url: "img23r3r"
          }
        }
        bookings: {
          1: {
            id: 1,
            reservation_code: "HMDFKENBKCRT4563ER",
            travelerId: 2,
            spotId: 1,
            checkIn: 4/10/2018 400PM,
            checkOut: 4/12/2018 1100AM,
            totalCost: 250,
            numGuests: 2
          }
        },
        reviews: {
          1: {
            id: 1,
            userId: 2,
            spotId: 1,
            accuracy: 5,
            communication: 5,
            cleanliness: 4,
            location: 3,
            checkInProcess: 5,
            value: 5,
            reviewDescription: "There was a lot more sand than I was expecting, but it was peaceful."
          },
          2: {
            id: 2,
            userId: 3,
            spotId: 1,
            accuracy: 5,
            communication: 5,
            cleanliness: 4,
            location: 3,
            checkInProcess: 5,
            value: 5,
            reviewDescription: "Nice place but watch out for Jawas."
          },
        }
      },
      errors: {
        login: ["Invalid email address or password"],
        bookingForm: ["check_in date can't be blank", "check_out date can't be blank"],
        reviews: ["review description can't be blank"]
      },
      ui: {
        loading: true/false
      },
      session: {
        currentUser: {
          id: 2,
          firstName: "Leia",
          avatar: "imgURLt4t4"
        }
      }
    }
