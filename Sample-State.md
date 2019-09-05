```javascript
{
	entities: {
		locations: {
			2: {
				id: 2,
				hostId: 17
				parkName: "Bullfrog Pond Campground",
				price: 35,
				maxOccupants: 8,
				minNights: 1,
				reviewIds: [2, 6, 11, 16],
				bringTent: true,
				bringVehicles: false,
				cabinProvided: false,
				toilet: true,
				pets: true,
				campfires: false,
				amenities: ["potable water", "kitchen", "bins"],
				activities: ["biking", "hiking", "wildlife watching"],
				terrain: ["forest", "redwoods", "river/stream"],
				description: "Located in Austin Creek State Recreation Area!",
				imageUrls: ["...", "....", "....."]
			}
		},
		bookings: {
			21: {
				id: 21,
				userId: 13,
				locationId: 2,
				hostId: 17
				bookedPrice: 35,
				numGuests: 4,
				checkinDate: 09/02/2019,
				checkoutDate: 09/05/2019
			}
		},
		reviews: {
			2: {
				id: 2,
				authorId: 29,
				locationId: 2,
				recommended: true,
				body: "We had a great time. Hiking the trails was awesome!"
				createdAt: 07/12/2017
			}
		},
		users: {
			17: {
				id: 17,
				firstName: "Ernie",
				lastName: "Man",
				email: "ernestjunman@gmail.com",
				ReviewIds: [79, 126, 30],
				hostedLocations: [39],
				iconImgUrl: "/pictures/ernie"
			}
		}
	},
	ui: {
			loading: true/false,
			modal: true,
			reviewSorting: ["recent", "best"]
		},
	errors: {
			signup: ["Not signed up yet"],
			login: ["Incorrect email/password"],
			checkInDate: ["Checkin date is unavailable"]
		},
	session: { currentUser: 98 }
}

```