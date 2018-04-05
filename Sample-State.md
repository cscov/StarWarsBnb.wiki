[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

```js {
      entities: {
        users: {
          1: {
            id: 1,
            first_name: "Luke",
            avatar: "imgURLt4t4",
            superhost: false
          }
          2: {
            id: 2,
            first_name: "Leia",
            avatar: "imgURLkjd4",
            superhost: false
          }
          3: {
            id: 3,
            first_name: "Obi-wan",
            avatar: "imgURLdkh1",
            superhost: false
          }
        }
        spots: {
          1: {
            id: 1,
            host_id: 1,
            rental_type: "entire house",
            planet: "Tatooine",
            title: "Cozy dwelling with scenic views",
            num_guests: 3,
            num_bedrooms: 2,
            num_baths: 2,
            num_beds: 2
            daily_rate: 100,
            description: "Some people may call Tatooine desolate, but we like to say that it's a haven for those who are looking to disappear.",
            basic_amenity_category: true,
            wifi: true,
            indoor_fireplace: false,
            TV: true,
            iron: false
             essentials: true,
             heating: false,
             air_conditioning: true,
             hot_water: true,
             facilities_amenity_category: true,
             parking: true,
             hot_tub: false,
             dining_amenity_category: true,
             kitchen: true,
             guest_access_amenity_category: true,
             lockbox: true,
             bed_bath_amenity_category: true,
             hangers: true,
             hair_dryer: false,
             shampoo: true,
             safety_amenity_category: true,
             fire_extinguisher: false,
             carbon_monoxide_detector: true,
             smoke_detector: true,
             first_aid_kit: true,
             not_included_amenity_category: true,
             washer: false,
             private_entrance: true,
             sleeping_arrangements: 1 queen bed, 1 twin bed,
             house rules: "no parties or events, no smoking, quiet hours start at 10PM",
             cancellation_policy: "Moderate: Cancel up to 5 days before check in and get a full refund (minus service fees). Cancel within 5 days of your trip and the first night is non-refundable, but 50% of the cost for the remaining nights will be refunded. Service fees are refunded when cancellation happens before check in and within 48 hours of booking.",
             getting_around: "We usually hitch up one of the banthas, or take but there is room to park your cruiser if you have one."
            address: "1 Sarlacc Lane, Mos Eisley, Tatooine",
            directions: "Head west from the Mos Eisley space port, and you will eventually run into our property.",
            house manual: "Please just do your dishes and take your shoes off in the house.",
            lock_instructions: "The door code is 1234."
          }
        },
        spot_photos: {
          1: {
            id: 1,
            photo_id: 1,
            spot_id: 1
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
            traveler_id: 2,
            spot_id: 1,
            check_in: "4/10/2018 400PM",
            check_out: "4/12/2018 1100AM",
            total_cost: 250
          }
        },
        reviews: {
          1: {
            id: 1,
            user_id: 2,
            spot_id: 1,
            accuracy: 5,
            communication: 5,
            cleanliness: 4,
            location: 3,
            check_in_process: 5,
            value: 5,
            review_description: "There was a lot more sand than I was expecting, but it was peaceful."
          },
          2: {
            id: 2,
            user_id: 3,
            spot_id: 1,
            accuracy: 5,
            communication: 5,
            cleanliness: 4,
            location: 3,
            check_in_process: 5,
            value: 5,
            review_description: "Nice place but watch out for Jawas."
          },
        }
      },
      errors: {
        login: ["Invalid email address or password"],
        booking_form: ["check_in date can't be blank", "check_out date can't be blank"],
        reviews: ["review description can't be blank"]
      },
      ui: {
        loading: true/false
      },
      session: {
        current_user: {
          id: 2,
          first_name: "Leia",
          avatar: "imgURLt4t4"
        }
      }
    }
