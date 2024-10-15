# Accessing detailed coverage results in HERON
**If checking coverage locally:**
- Run `coverage_scripts/check_py_coverage.sh`
- Navigate to `tests` directory
- In the `coverage_html_report` folder, open the `index.html` file

**If checking coverage by running the github action:**
- Find and download the github artifact of the coverage report in either of two ways:
  - From the pull request that generated the run of the github action, go to the PR's "Checks" tab. Click on "Artifacts" immediately below the tabs for the PR, and download "coverage_results"
![artifactLocationFromPR](https://github.com/user-attachments/assets/c4c4b537-6acf-418a-b4b1-2958655f11d8)

  - From anywhere in the HERON github, go to the repository's "Actions" tab and find and open the appropriate run of the github action. Scroll to the bottom of the page and download "coverage_results" under the "Artifacts" heading

![artifactLocationFromAction1](https://github.com/user-attachments/assets/355e3b50-b5fd-4fe4-9996-a4ffa87e5f8d)

![artifactLocationFromAction2](https://github.com/user-attachments/assets/ea47d45b-645a-40e3-8d2f-677a5578647a)

- The downloaded artifact will be zipped. To see the proper formatting when opening the report, first extract all files into a single folder
- In the new folder, open the `index.html` file

*Note: For the coverage report to behave as intended, the entire contents of the folder created are required, despite the fact that only the `index.html` file need be opened by the user*