**TrustpilotReviewCollector** is a PHP class designed to fetch and parse business profile and reviews from Trustpilot.com for a specified business unit ID. It supports pagination and allows customization of the number of reviews to fetch, sorting, and ordering. The class uses Symfony\DomCrawler and Symfony\HttpClient.

The fetched **profile** include details such as business, category, website, logo, rating, qualification, and total_reviews. 

The fetched **reviews** include details such as review ID, user, avatar, verified status,iso, title, URL, content, rating, time, answer, and answer_time.



# Table of Contents:
- [Installation](https://github.com/rrortega/trustpilot-review-collector/wiki/Trustpilot-Review-Collector#installation)
- [Usage](https://github.com/rrortega/trustpilot-review-collector/wiki/Trustpilot-Review-Collector#usage)
- [Methods](https://github.com/rrortega/trustpilot-review-collector/wiki/Trustpilot-Review-Collector#methods)
- [Example](https://github.com/rrortega/trustpilot-review-collector/wiki/Trustpilot-Review-Collector#example)
- [Contributing](https://github.com/rrortega/trustpilot-review-collector/wiki/Trustpilot-Review-Collector#contributing)
- [License](https://github.com/rrortega/trustpilot-review-collector/wiki/Trustpilot-Review-Collector#license)

# Installation
Clone the public repository from GitHub:

```bash 
git clone https://github.com/rrortega/trustpilot-review-collector.git
```

Include the TrustpilotReviewCollector class in your project:

```php 
require_once 'src/TrustpilotReviewCollector.php';
```

# Usage
Create a new instance of the TrustpilotReviewCollector class:

```php 
use RRO\Review\Collector\TrustpilotReviewCollector;
```
- $trustpilot = new TrustpilotReviewCollector($businessUnitId, $count, $orderBy, $order);
- $businessUnitId (string): ID of the Trustpilot account.
- $count (int): The number of reviews to return. -1 returns all reviews. Default: -1.
- $orderBy (string): The parameter by which to sort reviews. Default: 'time'. Accepts: 'time' or 'rating'.
- $order (string): Designates ascending or descending order of reviews. Default: 'desc'. Accepts: 'asc', 'desc'.
 

## Get the reviews:

```php 
$reviews = $trustpilot->getReviews();
```
## Get profile data:

```php 
$profile = $trustpilot->profileData();
```


## Methods:

**__construct($businessUnitId, $count = '-1', $orderBy = 'time', $order = 'desc')**
_Constructor method for creating a new instance of the TrustpilotReviewCollector class._

**getPageHtml($page = 1)**
_Retrieve the HTML content of the specified page._

**getReviews()**
_Collect all reviews from Trustpilot based on the parameters provided during instantiation._

**profileData()**
_Collect details from Trustpilot business profile based on the parameters provided during instantiation._

### Example
```php 
use RRO\Review\Collector\TrustpilotReviewCollector;

$businessUnitId = 'your_business_unit_id';
$count = 10;
$orderBy = 'rating';
$order = 'desc';

$trustpilot = new TrustpilotReviewCollector($businessUnitId, $count, $orderBy, $order);
$reviews = $trustpilot->getReviews();

print_r($reviews);

$profile=$trustpilot->profileData();
print_r($profile);
```

## Contributing
If you would like to contribute to the development of this class, please feel free to fork the repository, create a feature branch, and submit a pull request.

## License
This project is licensed under the MIT License. See the [LICENSE](https://chat.openai.com/LICENSE) file for details.