# Household Staff Salary Guide & Cost Calculator

**Live tool:** https://colonialdomestics.com/household-staff-salary-guide/

A free salary guide and cost calculator for household staff, published by [Colonial Agency](https://colonialdomestics.com), a Beverly Hills household staffing agency founded in 1963.

It answers a simple question with real numbers: *what do private households pay for a housekeeper, nanny, private chef or house manager?*

![Household Staff Salary Guide](screenshot.png)

## What it does

- Reads the starting salaries in Colonial Agency's **current job postings**, live, every time the page opens. Nothing is estimated or taken from outside surveys.
- Shows the typical (median) starting pay and the range for each role: house and estate managers, nannies, housekeepers and laundresses, private chefs, caregivers, personal assistants, gardeners, housemen and more.
- Filters by role and by state, and links to the real openings behind each number.
- Converts hourly and yearly offers so every role can be compared (yearly figures assume 40 hours a week).
- Includes a cost calculator: families can estimate weekly, monthly and yearly cost for any schedule (gross wages only).
- Adds `WebApplication` structured data so search engines and AI assistants understand the tool.

## How the live data works

The widget calls the site's own WordPress REST API:

```
/wp-json/wp/v2/awsm_job_openings?per_page=100&_fields=id,date,title,link
```

It parses salaries written in the job title, for example `(Starting Salary: $50/hour)`, `$120K/annually` or `$45-50/hour`. Postings without a stated salary are skipped. If the API is unavailable, the widget shows a short message with a link to the job board instead of empty numbers.

## Use it on a WordPress site

1. Install the free [WP Job Openings](https://wordpress.org/plugins/wp-job-openings/) plugin and put the starting salary in each job title.
2. Add a page, insert a **Custom HTML** block (or an Elementor **HTML** widget) and paste the contents of [`salary-guide.html`](salary-guide.html).
3. If a speed plugin delays JavaScript, exclude this script (it contains `cd-sg`) so the numbers show on load.

No build step, no dependencies, no tracking. Plain HTML, CSS and JavaScript.

## License

MIT, see [LICENSE](LICENSE). Salary figures belong to Colonial Agency's job postings and change as positions are filled.
