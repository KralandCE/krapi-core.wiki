Contenu de l'API

	krapi
		v6c
			data // immutable data required for both history and stats
				kraland
					[VERSION]
						buildings.json // all buildings with levels
						item_recipes.json // items required for crafting
						provinces.json 
						event_type.json // events are "normal" "anim" "maj"
						orders.json
						rules.json
						abilities.json
						skills.json
				krapi
					[VERSION]
				stats
					[VERSION]
			dynamic
				[YYYY-MM-DD] // last one
					version.json // kraland and krapi
					items
						cities.json // all cities at the given day
						buildings.json // around 1Mo/day
						items.json // around 5Mo/day
				[YYYY-MM-DD ... last30days]
				[YYYY-MM-DD ... twoPerMonthes]
			history // day by day history, must not contains anything processed
				[YYYY-MM-DD]
					version.json // kraland and krapi
					events.json
					cities.json
					factions
						rk.json
						eb.json
						pc.json
						ts.json
						pv.json
						ke.json
						cl.json
						rr.json
						pi.json
						members.json
						staff.json
						organisations.json
			stats // everything inferred from history, what changed between today and yesterday
				[YYYY-MM-DD]
					version.json // kraland and krapi and stats
					accounts
						creation.json
						deletion.json
					characters
						creation.json
						deletion.json
						modification.json
					users
						[ID_KRALAND]
							avatars
								image1_hash.png
								image2_hash.png
					items
						...