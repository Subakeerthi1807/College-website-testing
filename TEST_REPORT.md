# College Website Testing Report

## Website Tested
College Website: https://biew.ac.in/

## Testing Tool
Webpage Test

## Objective

The main objective of this testing is to check the performance
and loading behavior of the college website using Webpage Test.
The test results were analyzed based on page loading time,
content rendering, layout stability and other performance metrics.

## Test Results

The college website was tested using Webpage Test. The following
performance metrics were obtained from the test:

### Page Performance

- First Content full Paint (FCP): 1.593 seconds
- Largest Content full Paint (LCP): 2.762 seconds
- Cumulative Layout Shift (CLS): 0.419
- Time To First Byte (TTFB): 0.796 seconds
- Start Render: 1.6 seconds
- Speed Index: 3.586 seconds
- Total Blocking Time: 0.435 seconds
- Page Weight: 6 MB
- Document Complete: 2.783 seconds
- Total Time: 8.74 seconds
- Total Requests: 150
- Data Consumed: 5 MB

### Real-World Usage Metrics

The real-world performance data shown in the report was:

- First Content full Paint: 2.26 seconds – Needs Improvement
- Largest Content full Paint: 3.80 seconds – Needs Improvement
- Cumulative Layout Shift: 0.47 – Poor

These values indicate that the website may take some additional
time to display important content for some real-world users.
The layout stability also needs improvement.

## Observations

1. The First Content Full Paint was 1.593 seconds, which means
   the first visible content appeared relatively quickly during
   the test.

2. The Largest Content full Paint was 2.762 seconds. This shows
   that the main content of the page took more time to load.

3. The Cumulative Layout Shift value was 0.419, indicating that
   the page layout may shift while loading.

4. The Time To First Byte was 0.796 seconds, showing the time
   taken by the server to start responding.

5. The total page weight was around 6 MB and the website made
   150 requests during the test.

6. The real-world metrics showed that FCP and LCP need
   improvement, while CLS was marked as poor.

## Suggestions for Improvement

- Optimize and compress large images used on the website.
- Reduce unnecessary network requests.
- Minimize CSS and JavaScript files where possible.
- Improve page loading and rendering performance.
- Reduce layout shifts by specifying proper dimensions for
  images and other page elements.
- Optimize the website for users with slower network connections.

## Conclusion

The college website is functional and the initial content loads
within a reasonable time during the test. However, the testing
results show that there is room for improvement in loading
performance and layout stability.

The real-world usage metrics particularly indicate that
Largest Content full Paint and Cumulative Layout Shift should be
given attention. Optimizing images, reducing unnecessary
requests and improving page layout stability can help improve
the overall website performance.

## Screenshots

The screenshots of the WebPageTest analysis results are uploaded
along with this report in this repository.
