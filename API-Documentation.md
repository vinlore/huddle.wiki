## Authentication

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| POST      | `/api/auth/register`                                     |               |
| POST      | `/api/auth/login`                                        |               |
| POST      | `/api/auth/logout`                                       |               |
| POST      | `/api/auth/confirm`                                      |               |

## Activity Log

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/activities`                                        |               |

## Roles

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/roles`                                             |               |
| POST      | `/api/roles`                                             |               |
| PUT       | `/api/roles/{rid}`                                       |               |
| DELETE    | `/api/roles/{rid}`                                       |               |

## Users

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/users`                                             |               |
| PUT       | `/api/users/{uid}`                                       |               |
| POST      | `/api/users/{uid}/activities`                            |               |
| PUT       | `/api/users/{uid}/updatePassword`                        |               |
| PUT       | `/api/users/{uid}/resetPassword`                         |               |

## Profiles

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/users/{uid}/profiles`                              |               |
| POST      | `/api/users/{uid}/profiles`                              |               |
| PUT       | `/api/users/{uid}/profiles/{pid}`                        |               |
| DELETE    | `/api/users/{uid}/profiles/{pid}`                        |               |
| GET       | `/api/profiles/{pid}/conferences`                        |               |
| GET       | `/api/profiles/{pid}/events`                             |               |
| GET       | `/api/profiles/{pid}/rooms`                              |               |
| GET       | `/api/profiles/{pid}/conferences/vehicles`               |               |
| GET       | `/api/profiles/{pid}/events/vehicles`                    |               |

## Conferences

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}`                                 |               |
| POST      | `/api/conferences`                                       |               |
| GET       | `/api/conferences/{cid}`                                 |               |
| PUT       | `/api/conferences/{cid}`                                 |               |
| DELETE    | `/api/conferences/{cid}`                                 |               |
| GET       | `/api/conferences/status/{status}`                       |               |
| GET       | `/api/conferences/{cid}/events/status/{status}`          |               |

## Events

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/events`                          |               |
| POST      | `/api/conferences/{cid}/events`                          |               |
| GET       | `/api/conferences/{cid}/events/{eid}`                    |               |
| PUT       | `/api/conferences/{cid}/events/{eid}`                    |               |
| DELETE    | `/api/conferences/{cid}/events/{eid}`                    |               |
| GET       | `/api/events/status/{status}`                            |               |

## Accommodations

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/accommodations`                  |               |
| POST      | `/api/conferences/{cid}/accommodations`                  |               |
| GET       | `/api/conferences/{cid}/accommodations/{aid}`            |               |
| PUT       | `/api/conferences/{cid}/accommodations/{aid}`            |               |
| DELETE    | `/api/conferences/{cid}/accommodations/{aid}`            |               |

## Rooms

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/accommodations/{aid}/rooms`                        |               |
| POST      | `/api/accommodations/{aid}/rooms`                        |               |
| PUT       | `/api/accommodations/{aid}/rooms/{rid}`                  |               |
| DELETE    | `/api/accommodations/{aid}/rooms/{rid}`                  |               |

### Guests

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/rooms/{rid}/guests`                                |               |
| POST      | `/api/rooms/{rid}/guests`                                |               |
| DELETE    | `/api/rooms/{rid}/guests/{pid}`                          |               |

## Inventory

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/inventory`                       |               |
| POST      | `/api/conferences/{cid}/inventory`                       |               |
| GET       | `/api/conferences/{cid}/inventory/{iid}`                 |               |
| PUT       | `/api/conferences/{cid}/inventory/{iid}`                 |               |
| DELETE    | `/api/conferences/{cid}/inventory/{iid}`                 |               |

## Vehicles (Conferences)

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/vehicles`                        |               |
| POST      | `/api/conferences/{cid}/vehicles`                        |               |
| GET       | `/api/conferences/{cid}/vehicles/{vid}`                  |               |
| PUT       | `/api/conferences/{cid}/vehicles/{vid}`                  |               |
| DELETE    | `/api/conferences/{cid}/vehicles/{vid}`                  |               |

### Passengers

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/vehicles/{vid}/passengers`       |               |
| POST      | `/api/conferences/{cid}/vehicles/{vid}/passengers`       |               |
| DELETE    | `/api/conferences/{cid}/vehicles/{vid}/passengers/{pid}` |               |

## Vehicles (Events)

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/events/{eid}/vehicles`                             |               |
| POST      | `/api/events/{eid}/vehicles`                             |               |
| GET       | `/api/events/{eid}/vehicles/{vid}`                       |               |
| PUT       | `/api/events/{eid}/vehicles/{vid}`                       |               |
| DELETE    | `/api/events/{eid}/vehicles/{vid}`                       |               |

### Passengers

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/events/{eid}/vehicles/{vid}/passengers`            |               |
| POST      | `/api/events/{eid}/vehicles/{vid}/passengers`            |               |
| DELETE    | `/api/events/{eid}/vehicles/{vid}/passengers/{pid}`      |               |

## Managers (Conferences)

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/managers`                        |               |
| POST      | `/api/conferences/{cid}/managers`                        |               |
| DELETE    | `/api/conferences/{cid}/managers/{uid}`                  |               |

## Managers (Events)

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/events/{eid}/managers`                             |               |
| POST      | `/api/events/{eid}/managers`                             |               |
| DELETE    | `/api/events/{eid}/managers/{uid}`                       |               |

## Attendees (Conferences)

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/conferences/{cid}/attendees`                       |               |
| POST      | `/api/conferences/{cid}/attendees`                       |               |
| GET       | `/api/conferences/{cid}/attendees/{pid}`                 |               |
| PUT       | `/api/conferences/{cid}/attendees/{pid}`                 |               |
| DELETE    | `/api/conferences/{cid}/attendees/{pid}`                 |               |

## Attendees (Events)

| Method    | Path                                                     | Description   |
|-----------|----------------------------------------------------------|---------------|
| GET       | `/api/events/{eid}/attendees`                            |               |
| POST      | `/api/events/{eid}/attendees`                            |               |
| GET       | `/api/events/{eid}/attendees/{pid}`                      |               |
| PUT       | `/api/events/{eid}/attendees/{pid}`                      |               |
| DELETE    | `/api/events/{eid}/attendees/{pid}`                      |               |
