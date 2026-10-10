| Entity | Example attributes |
|---|---|
| Member | member_id, membership_number, given_name, family_name, email, phone, registered_at, membership_status, approved_at, approved_by_staff_id |
| Book | book_id, isbn, title, edition, publication_date, description, publisher_id |
| BookCopy | copy_id, book_id, barcode, acquired_on, shelf_location, condition, circulation_status |
| Loan | loan_id, member_id, copy_id, checked_out_at, due_at, returned_at, issued_by_staff_id, received_by_staff_id |
| Reservation | reservation_id, member_id, book_id, requested_at, status, allocated_copy_id, ready_at, pickup_deadline |