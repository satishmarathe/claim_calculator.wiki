**#1**
We were trying to unit test the controller :
`@CrossOrigin

 @PostMapping(path="/tiered/calc")	
	public ResponseEntity<?> getTieredClaim(@RequestBody ClaimRequestDto claimRequestDto) {`

The 'ClaimRequestDto' has two LocalDate fields 

The problem we were encountering was:

***
Stacktrace :
>>>> to date = <<<<<< 2019-07-02
2019-11-26 20:24:39.056  WARN 12272 --- [           main] .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.http.converter.HttpMessageNotReadableException: JSON parse error: Expected array or string.; nested exception is com.fasterxml.jackson.databind.exc.MismatchedInputException: Expected array or string.
 at [Source: (PushbackInputStream); line: 1, column: 41] (through reference chain: com.profectus.product.claim.calculator.dto.ClaimRequestDto["fromDate"])]

MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /claim/tiered/calc
       Parameters = {}
          Headers = [Content-Type:"application/json;charset=UTF-8", Accept:"application/json"]
             Body = {"productTypeSource":"merch","fromDate":{"year":2019,"month":"JULY","dayOfMonth":2,"monthValue":7,"era":"CE","dayOfWeek":"TUESDAY","dayOfYear":183,"leapYear":false,"chronology":{"id":"ISO","calendarType":"iso8601"}},"toDate":{"year":2019,"month":"JULY","dayOfMonth":2,"monthValue":7,"era":"CE","dayOfWeek":"TUESDAY","dayOfYear":183,"leapYear":false,"chronology":{"id":"ISO","calendarType":"iso8601"}}}
    Session Attrs = {}

Handler:
             Type = com.profectus.product.claim.calculator.controller.TieredClaimController
           Method = com.profectus.product.claim.calculator.controller.TieredClaimController#getTieredClaim(ClaimRequestDto)

Async:
    Async started = false
     Async result = null

Resolved Exception:
             Type = org.springframework.http.converter.HttpMessageNotReadableException


***
WE found the solution mentioned here:
https://stackoverflow.com/questions/49897948/how-do-you-convert-the-localdate-field-to-json


***
#2
We are mocking a response and returning it back while unit testing controller.
So we expect the response to have data .
However we get a empty / null response 👍 
`MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = [Vary:"Origin", "Access-Control-Request-Method", "Access-Control-Request-Headers", Content-Type:"application/json"]
     Content type = application/json
            ** Body = []**
    Forwarded URL = null
   Redirected URL = null
          Cookies = []

Finally found root cause and solution.

We were making the call this way :
`doReturn(mockTieredClaimDtoList).when(tieredClaimService).calculateClaim(postClaimRequestDto);`

However the correct way to call is 👍 
`doReturn(mockTieredClaimDtoList).when(tieredClaimService).calculateClaim(**any()**);`

NOTE the difference - we do NOT pass the actual DTO as a response but we state it as a method : any()

This change helped resolve the issue of empty response in Unit test


***
#3 How to speed up our unit tests ?
One observation while testing the controller was that though we were mocking the service response ( thereby not making a call to any database ) - the db insert , db creation etc was being done.
This is unnecessary and a waste of time .
This is was the offending code in our unit test class :
`@ExtendWith(SpringExtension.class)
@SpringBootTest
@AutoConfigureMockMvc
class TieredClaimControllerTest {`

This needed to be changed to  
`@ExtendWith(SpringExtension.class)
@WebMvcTest(controllers = TieredClaimController.class)
class TieredClaimControllerTest {`


***
**#4** Unit testing a Service method which internally uses another service's method

Consider this example:
We want to test this service method 

`@Service

public class TieredClaimServiceImpl implements TieredClaimService {
	@Autowired
	private DiscountTierService discountTierService;
public List <TieredClaimDto>  calculateClaim(ClaimRequestDto claimRequestDto) {
    List<DiscountTierDto> discountTierList = discountTierService.get();
` 

Here we are internally using the 'DiscountTierService' which itself makes database calls.

Now when we unit test we want to isolate our tests ( so we mock db calls ) 
So in this case we want to mock the call made by the service 'DiscountTierService ' BUT ....
This service is NOT called directly it is getting called indirectly ....

So the first layman approach to unit test was:
`@ExtendWith(SpringExtension.class)
@SpringBootTest
class TieredClaimServiceTest {
@Autowired
	private DiscountTierService discountTierService;
/** this line gives below exception **/
doReturn(mockDiscountTierList).when(discountTierService).get();`

This gave the following exception
> org.mockito.exceptions.misusing.NotAMockException:

Argument passed to when() is not a mock!
Example of correct stubbing:
    doThrow(new RuntimeException()).when(mock).someMethod();
        at com.profectus.product.claim.calculator.service.TieredClaimServiceTest.tieredClaimPositiveScenario(TieredClaimServiceTest.java:67)


So the correct way to mock is:
Remove the autowiring of discountTierService ( delete all of that code ) 
Then within the method write this line:
`DiscountTierService discountTierService = mock(DiscountTierService.class);`

Here is the complete code:
> @ExtendWith(SpringExtension.class)
@SpringBootTest
class TieredClaimServiceTest {

	@Autowired
	private TieredClaimService tieredClaimService;	

	@MockBean
	private SalesRepository salesRepository;	

	//@Autowired
	//private DiscountTierService discountTierService;	

	@Test
	@DisplayName("POST /claim/tiered/calc - Positive Business scenario we should get back Response")
	void tieredClaimPositiveScenario() throws Exception {
		
		/** this is a critical piece - NOTE that we have commented off the autowiring of this service in this test 
         of ours since 
		 * this service method is not called directly so if we want to mock such methods then we need to explcitly 
         mock the class  
		 */
		DiscountTierService discountTierService = mock(DiscountTierService.class);