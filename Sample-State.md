[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

```{
    entities: {
      users: {
        1: {
          id: 1,
          first_name: "Luke",
          avatar: "imgURLt4t4"
        }
        2: {
          id: 2,
          first_name: "Leia",
          avatar: "imgURLkjd4"
        }
        3: {
          id: 3,
          first_name: "Obi-wan",
          avatar: "imgURLdkh1"
        }
      }
      spots: {
        1: {
          id: 1,
          rental_type: "entire house",
          planet: "Tatooine",
          title: "Cozy dwelling with scenic views",
          price: 100,
          num_stars: 5,
          num_reviews: 2,
          planet_description: "Some people may call Tatooine desolate, but we like to say that it's a haven for those who are looking to disappear.",
          host_id: 1,
          address: "1 Sarlacc Lane, Mos Eisley, Tatooine"
        }
      },
      bookings: {
        1: {
          id: 1,
          reservation_code: "HMDFKENBKCRT4563ER",
          traveler_id: 2,
          spot_id: 1,
          check_in: 4/10/2018 4:00PM,
          check_out: 4/12/2018 11:00AM,
          total_cost: 250
        }
      },
      reviews: {
        1: {
          id: 1,
          user_id: 2,
          spot_id: 1,
          review_description: "There was a lot more sand than I was expecting, but it was peaceful."
        },
        2: {
          id: 2,
          user_id: 3,
          spot_id: 1,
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
