Completed ==> Authentication:
/api/auth/login: POST request for user login.
/api/auth/register: POST request for user registration.
/api/auth/reset-password: POST request to initiate a password reset process.

Completed ==> Job Listings:
/api/jobs: GET request to fetch all job listings.
/api/jobs/:id: GET request to fetch a specific job listing by ID.
/api/jobs: POST request to create a new job listing (requires authentication).
/api/jobs/:id: PUT request to update a job listing (requires authentication and ownership verification).
/api/jobs/:id: DELETE request to delete a job listing (requires authentication and ownership verification).

==> Job Applications:
/api/applications: GET request to fetch all job applications for the authenticated user.
/api/applications/:id: GET request to fetch a specific job application by ID.
/api/applications: POST request to submit a job application (requires authentication).
/api/applications/:id: PUT request to update a job application (requires authentication and ownership verification).
/api/applications/:id: DELETE request to withdraw a job application (requires authentication and ownership verification).

Completed (linked to authentication)  ==> User Profile:
/api/profile: GET request to fetch the authenticated user's profile information.
/api/profile: PUT request to update the authenticated user's profile (requires authentication).

==> Search and Filters:
/api/jobs/search: GET request to search for jobs based on various criteria such as keywords, location, salary range, etc.
/api/jobs/filters: GET request to fetch available filters for job search (e.g., job categories, locations, etc.).

==> Admin Functionality (if applicable):
/api/admin/users: GET request to fetch all users (admin-only).
/api/admin/jobs: GET request to fetch all job listings (admin-only).
/api/admin/users/:id: PUT request to update user information (admin-only).
/api/admin/jobs/:id: PUT request to update job listings (admin-only).
/api/admin/users/:id: DELETE request to delete a user (admin-only).
/api/admin/jobs/:id: DELETE request to delete a job listing (admin-only).

==> Miscellaneous:
/api/stats: GET request to fetch statistics related to the job board platform (e.g., total number of job listings, active users, etc.).
