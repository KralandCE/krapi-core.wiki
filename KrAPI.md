Contenu de l'API

	krapi
		v6c
			data
				kraland
					[VERSION]
						buildings.json // all buildings with levels
						item_recipes.json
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
			history
				[YYYY/MM/DD]
					version.json
					dynamic // may be pruned
						cities.json // all cities at the given day
						buildings.json // around 1Mo/day
						items.json // around 5Mo/day
					static
						events.json
						cities.json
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
					users
						[ID_KRALAND]
							avatars
								fetched_url.json // should we store visited url to avoid redownloading them ? What about random avatars ?
								image1_hash.png
								image2_hash.png
			stats
				[YYYY/MM/DD]
					version.json
					dynamic
						...
					static
						account_creations.json
						account_deletions.json
						character_creations.json
						character_deletions.json
						character_modifications.json
					