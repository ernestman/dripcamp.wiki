```javascript
{
	entities: {
		campgrounds: {
			2: {
				id: 2,
				hostId: 17,
				name: "Cedar Arms Campground",
				location: "Seattle",
				price: 50,
				latitude: 1.123456,
				longitude: 1.123456,
				minNights: 1,
				maxGuests: 6,
				numSites: 4,
				cabin: false,
				parking: true,
				campfires: false,
				toilets: true,
				pets: true,
				wifi: false,
				bins: true,
				potableWater: false,
				showers: true,
				picnicTable: false,
				kitchen: false,
				activities: ["biking", "hiking", "wildlife watching"],
				checkinTime: "After 2pm",
				checkoutTime: "Before 11am",
				description: "Located in Austin Creek State Recreation Area!"
			}
		},
		bookings: {
			21: {
				id: 21,
				campgroundId: 2,
				userId: 13,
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
				campgroundId: 2,
				recommended: true,
				body: "We had a great time. Hiking the trails was awesome!",
				createdAt: 07/12/2017
			}
		},
		users: {
			17: {
				id: 17,
				firstName: "Ernie",
				lastName: "Man",
				email: "ernestjunman@gmail.com",
				zipcode: 94111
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
	session: { currentUserId: 98 }
}

```