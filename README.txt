STAR CAR RENTAL - शुरुआती Android-ready web app prototype

कैसे चलाएँ:
1. ZIP खोलें।
2. index.html को मोबाइल/कंप्यूटर के ब्राउज़र में खोलें।
3. Customer टैब से बुकिंग रिक्वेस्ट WhatsApp पर भेजने का डेमो देखें।
4. Admin टैब में username suhailahmad और कोई demo password डालकर demo panel खोलें।
5. किराये बदलें; ये केवल उसी ब्राउज़र/डिवाइस में localStorage में सेव होते हैं।

महत्वपूर्ण:
- यह अभी APK नहीं है और लाइव सर्वर ऐप नहीं है।
- Admin login demo-only है; असली सुरक्षा/OTP के लिए backend और SMS provider चाहिए।
- UPI ID अभी जानकारी के रूप में दिखाई गई है; पेमेंट verify/collect करने वाला gateway नहीं जुड़ा।
- ग्राहक बुकिंग WhatsApp message draft के रूप में जाती है; बुकिंग की पुष्टि मालिक करेगा।
- App को public/live करने से पहले secure backend, database, payment gateway, privacy policy, terms, vehicle availability और driver/self-drive verification जोड़ना होगा।


UPDATED DEMO FEATURES:
- 10% advance amount estimate for every vehicle (based on displayed rental rate and days).
- Customer must accept the advance/non-refundable policy before sending a booking request.
- Security type and details: Bike, Car, Cash/UPI deposit, or Other; vehicle registration number and owner name are recorded for Bike/Car.
- Admin inventory editor: vehicle registration number, total, booked, maintenance, and available count.
- Admin Security Register with a Returned status action.
IMPORTANT: This is still a local browser demo. It does NOT collect online payments, send documents to a server, provide secure admin authentication, or automatically confirm bookings. Records are stored only in that browser/device. Use a secure backend and proper legal terms before real customer use.


HOURLY BOOKING UPDATE:
- Customers can request 6-hour, 12-hour, or 24-hour bookings and select pickup date/time.
- Admin can set separate 6-hour, 12-hour, 24-hour rental rates and per-extra-hour late charges for each vehicle.
- 10% advance estimate is calculated from the selected duration's configured rate.
- Late charge is displayed to the customer and included in the WhatsApp booking request.
IMPORTANT: Late charges are shown as policy/pricing information; this demo does not track actual return time or automatically calculate/collect late fees. Rates must be configured by Admin. If a rate is zero, the price remains to be confirmed. This remains a local browser demo with no server, online payment, or secure cross-device sync.


DATE-WISE AVAILABILITY UPDATE:
- Customer selects booking date and sees available/not available status for the selected car.
- Admin can set a date-specific blocked/booked unit count for each car, with an optional note.
- Admin must keep date-specific blocks updated when a booking is confirmed or a vehicle is taken out of service.
IMPORTANT: This local demo does not receive WhatsApp booking confirmations automatically, does not sync between devices, and cannot guarantee real-time availability across multiple phones. Availability shown is based only on the records entered in this same browser/device. A shared secure backend and booking workflow are required for true live availability.
