# search-as-a-service-egress

* **Egress**  Refers to any access that involves an API client or resources within the service perimeter and resources outside a service perimeter. 

* Examples:
 * A Compute Engine client within a service perimeter called a Compute Engine creates an operation where the image resource is outside the perimeter.
 A Cloud Storage client – within or outside the perimeter – that calls a copy command where one bucket is within the perimeter and the other bucket is 
 outside it.
* We are creating the entity class SolrSearchResponseDTO with parameters solrDocuments.


```


@Data
@NoArgsConstructor
@Component
public class SolrSearchResponseDTO {

	private  Object solrDocuments;
	
	}

```