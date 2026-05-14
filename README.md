# The functional requirements are:
- **URL Shortening**: Users should be able to input a long URL and receive a unique, shortened alias. The shortened URL should use a compact format with English letters and digits to save space and ensure uniqueness.
- **URL Redirection**: When users access a shortened URL, the service should redirect them seamlessly to the original URL with minimal delay.
- **Link Analytics**: The system should be able to track the number of times each shortened URL is accessed to provide insights into link usage.​	
# The scale of the system is:
- 100M Daily Active Users
- Read:write ratio = 100: 1
- Data retention for 5 years
- Assuming 1 million write requests per day
- Assuming each entry is about 500 bytes
