NB NOTE TO LECTURER:
Please find the SQL code for the database incase the import fails

CREATE TABLE tickets (
    TicketID INT AUTO_INCREMENT PRIMARY KEY,
    PassengerName VARCHAR(100) NOT NULL,
    Destination VARCHAR(100) NOT NULL,
    TicketClass VARCHAR(50) NOT NULL,
    FinalPrice DOUBLE NOT NULL
);