Access API documentation

URL: /access

Entering the garage

/access/enter
    POST
        Description: Enter the garage with an existing reservation. One of the following must be provided: reservationCode, or plateNumber and plateState
        Params:
            Number garageId - the garage ID number
            String plateNumber - Optional. A license plate number
            String plateState - Optional. The issuing state/government
            String reservationCode - Optional. A code given to users for their reservations

        Responses:
            Found:
                status: 200
                body: { spaceNumber, floorNumber }

            Incomplete:
                status: 400
                body: { message: ‘Incomplete request.’ }
                description: request must include garageId. Either a reservationCode or (plateNumber and plateState) must be passed in

            NoResults:
                status: 404
                body: { message: ‘No valid reservation found.’ }
                description: Request was properly formed, but there were no reservations for this time at this garage for this vehicle/code

            NoSpace:
                status: 409
                body: { message: 'No empty parking spaces at this time.'}
                description: Reservation was valid, but the garage is full and cannot assign an empty parking space.

            InvalidState:
                status: 400
                body: { message: 'Reservation state could not be modified.' }
                description: Attempt at changing state of reservation failed.

            Failed:
                status: 400
                body: { message: 'Reservation failed to update.' }
                description: Reservation failed to persist its new state to the DB

/access/exit
    POST
        Description: Exit the garage with an existing reservation. One of the following must be provided: reservationCode, or plateNumber and plateState
        Params:
            Number garageId - the garage ID number
            String plateNumber - Optional. A license plate number
            String plateState - Optional. The issuing state/government
            String reservationCode - Optional. A code given to users for their reservations

        Responses:
            Found:
                status: 200

            Incomplete:
                status: 400
                body: { message: ‘Incomplete request.’ }
                description: request must include garageId. Either a reservationCode or (plateNumber and plateState) must be passed in

            NoResults:
                status: 404
                body: { message: ‘No valid reservation found.’ }
                description: Request was properly formed, but there were no reservations for this time at this garage for this vehicle/code

            NoSpaceAssigned:
                status: 400
                body: { message: 'Failed to find the space assigned to the reservation.'}
                description: Reservation was valid, but there is no parking space assigned to the vehicle to free at exit time.

            InvalidState:
                status: 400
                body: { message: 'Reservation state could not be modified.' }
                description: Attempt at changing state of reservation failed.

            Failed:
                status: 400
                body: { message: 'Failed to update reservation and parking space.' }
                description: Reservation or Space failed to persist their new state to the DB