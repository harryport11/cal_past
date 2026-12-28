# नमुना नगरपालिका कर गणना प्रणाली

यो संस्करणमा PT Manual, PT, Malpot, व्यवसाय कर, दर सेटअप र प्रयोग विधि छन्।

दर तथा गणना प्रणालीको आधार: [PT-lmc (e7fbbfb)](https://github.com/taxlalitpurmun-dotcom/PT-lmc/commit/e7fbbfbc4319ca3b1e499fb1ddaba3a999b97548)। यो नमुना प्रणाली हो; दरहरू स्रोत परियोजनाअनुसार राखिएका छन्।
GitHub Pages का लागि कुनै build, npm, database वा server आवश्यक छैन।

## प्रकाशन गर्ने तरिका
1. ZIP Extract गर्नुहोस्।
2. GitHub मा नयाँ Public repository बनाउनुहोस् (उदाहरण: lmc-tax) वा आफ्नै विद्यमान repository खोल्नुहोस्।
3. Add file > Upload files बाट ZIP भित्रका फाइलहरू repository को root मा राख्नुहोस्। ZIP फाइल आफैँ अपलोड नगर्नुहोस्। index.html, पाँच JavaScript फाइल, चार WOFF फन्ट र FONT-LICENSE.txt एकै तहमा हुनुपर्छ।
4. Commit changes गर्नुहोस्।
5. Settings > Pages > Source: Deploy from a branch > Branch: main (वा फाइल भएको branch), Folder: /(root), Save।
6. Deployment पछि Settings > Pages मा देखाइएको HTTPS URL खोल्नुहोस्।
   यस परियोजनाको URL: [https://harryport11.github.io/cal_past/](https://harryport11.github.io/cal_past/) ।

आधिकारिक निर्देशन: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## ध्यान दिनुहोस्
- दर सेटअपको पहिलेको पासवर्ड यथावत् छ। यो केवल browser-side interface lock हो, server-side access control होइन। सार्वजनिक repository वा site बाट source code र दरहरू हेर्न सकिन्छ।
- दर सेटअपमा गरिएका परिवर्तन सोही browser को local storage मा रहनेछन्, सबै प्रयोगकर्तामा स्वतः लागू हुँदैनन्।
- HTTPS मा चलाउँदा दर सेटअपको पासवर्ड जाँच चल्छ।
- २०८३/८४ जग्गाको दर उपलब्ध नभएको अवस्थामा सम्पत्ति करमा पहिलेको सहमतिअनुसार २०८२/८३ को दर प्रयोग भएको छ।
- व्यवसाय करको गणनामा मूल कर मात्र समावेश छ; जरिवाना वा छुट छैन। ऐतिहासिक खाली दरमा अघिल्लो उपलब्ध वर्षको दर प्रयोग गरिन्छ; २०८३/८४ को दर स्रोतअनुसार यथावत् छ।
- आधिकारिक प्रयोगअघि दर र गणना प्रमाणित गर्नुहोस्।
