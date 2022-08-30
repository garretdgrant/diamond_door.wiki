## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - current user's show page - contains saved jobs/reviews show, update, and delete
* `POST /api/users` - signup page
### session
* `POST /api/session` - login page
* `DELETE /api/session` - logout
### companies
* `GET /api/companies` - company index
* `GET /api/companies/:company_id` - company show page - contains review form and index
### jobs
* `GET /api/jobs` - jobs - index
* `GET /api/jobs/:job_id` job show page
* `POST /api/jobs` - save a job
* `DELETE /api/jobs` - delete a saved job
### reviews
* `GET /api/reviews/:company_id` - review index for a company
* `POST /api/reviews` - add a review 
* `PATCH /api/reviews` - edit a review
* `DELETE /api/reviews` - delete a review