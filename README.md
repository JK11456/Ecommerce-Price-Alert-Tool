import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.select.Elements;
import java.io.IOException;

public class PriceTracker {

    private static final String PRODUCT_URL = "https://www.example-ecommerce.com/product/item-id"; 
    private static final double TARGET_PRICE = 500.00; // Your desired maximum price
    
    // NOTE: CSS Selectors are CRITICAL and must be found by inspecting the target website.
    // The selector below is a GENERIC EXAMPLE.
    private static final String PRICE_CSS_SELECTOR = "span.product-price"; 

    public static void main(String[] args) {
        try {
            double currentPrice = getCurrentPrice(PRODUCT_URL, PRICE_CSS_SELECTOR);

            System.out.println("Product URL: " + PRODUCT_URL);
            System.out.println("Target Price: $" + TARGET_PRICE);
            System.out.println("Current Price: $" + currentPrice);
            
            checkPriceAlert(currentPrice);
            
        } catch (IOException e) {
            System.err.println("Error connecting to the URL or parsing data: " + e.getMessage());
        } catch (NumberFormatException e) {
            System.err.println("Error: Could not convert the scraped text to a number.");
        }
    }

    /**
     * Connects to the URL, scrapes the price, and returns it as a double.
     */
    private static double getCurrentPrice(String url, String selector) throws IOException, NumberFormatException {
        // 1. Connect to the website and get the HTML Document
        Document document = Jsoup.connect(url)
                                 // Add a user agent to mimic a real browser (optional but recommended)
                                 .userAgent("Mozilla/5.0")
                                 .get();

        // 2. Select the HTML element containing the price
        Elements priceElements = document.select(selector);

        if (priceElements.isEmpty()) {
            throw new IOException("Price element not found using the selector: " + selector);
        }
        
        // 3. Extract the text and clean it
        String priceText = priceElements.first().text();
        
        // Remove currency signs, commas, and trim whitespace
        String cleanedPrice = priceText.replaceAll("[^\\d.]", "").trim(); 
        
        // 4. Convert the cleaned string to a double
        return Double.parseDouble(cleanedPrice);
    }
    
    /**
     * Checks if the price is below the target and prints an alert.
     */
    private static void checkPriceAlert(double currentPrice) {
        if (currentPrice <= TARGET_PRICE) {
            System.out.println("\n*** PRICE ALERT! ***");
            System.out.println("The current price is at or below your target!");
        } else {
            System.out.println("\nNo alert needed. Price is still higher than target.");
        }
    }
}
