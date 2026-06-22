# Jyotish Mitra

Vedic astrology prediction app — Prokerala API (exact calculations) + Claude API (Hindi interpretation).

## Architecture

```
Browser (public/index.html)
    |
    v
Netlify Function: get-chart.js  -->  Prokerala API (OAuth2 token + kundli/planet-position/dasha)
    |
    v
Netlify Function: get-prediction.js  -->  Claude API (Hindi prediction text)
    |
    v
Browser display
```

## Netlify pe Deploy karne ke steps

### 1. Site banao
- Netlify dashboard pe jaake "Add new site" > "Deploy manually" (drag-and-drop folder)
  ya GitHub repo se connect karo.

### 2. Environment Variables set karo
Netlify dashboard > Site settings > Environment variables mein ye 3 add karo:

| Key | Value |
|---|---|
| `PROKERALA_CLIENT_ID` | Aapka Prokerala Client ID |
| `PROKERALA_CLIENT_SECRET` | Aapka NAYA regenerated Client Secret (purana wala kabhi use mat karo) |
| `GEMINI_API_KEY` | Aapki Google AI Studio Gemini API key (aistudio.google.com se free milti hai) |

**Zaroori**: Inhe kahin bhi code mein hardcode mat karo — sirf Netlify ke environment variables mein.

### 3. Authorized JavaScript Origins update karo
Deploy hone ke baad jo Netlify URL milega (jaise `jyotish-mitra-xyz.netlify.app`),
use Prokerala dashboard ke "Authorized JavaScript Origins" mein add karo.

### 4. Deploy
Netlify khud functions ko detect kar lega `netlify.toml` ke config se.

## Local testing (vaikalpik)

Agar local pe test karna ho to Netlify CLI use karo:

```bash
npm install -g netlify-cli
netlify dev
```

`.env` file banao (ye file kabhi commit mat karna, `.gitignore` mein already hai):

```
PROKERALA_CLIENT_ID=your_id
PROKERALA_CLIENT_SECRET=your_secret
GEMINI_API_KEY=your_key
```

## Important Notes

- Ayanamsa default **Lahiri** (value 1) hai — ye most-used Vedic standard hai
- Prokerala free tier: 5,000 credits/month, 5 requests/min — personal use ke liye kaafi hai
- **Gemini free tier** abhi use ho raha hai: `gemini-2.5-flash` model, roughly 10 requests/min aur 500 requests/day ki limit hai. Personal/testing use ke liye kaafi hai, lekin agar limit cross ho jaye to thodi der wait karke retry karo
- Gemini prediction sirf interpretation karta hai — saare planetary calculations Prokerala (Swiss Ephemeris) se exact aate hain
- App mein clear disclaimer hai ki important decisions ke liye qualified astrologer se consult karein

## Future: Claude API pe shift karna

Jab apne khud ke jyotish formulas develop karke paid Claude API pe jaana ho, sirf `netlify/functions/get-prediction.js` file change karni hogi:

1. `GEMINI_API_KEY` env variable hata ke `ANTHROPIC_API_KEY` add karo
2. Fetch URL `https://api.anthropic.com/v1/messages` kar do, model `claude-sonnet-4-6`
3. Request/response format Anthropic Messages API ke hisaab se badlo (headers: `x-api-key`, `anthropic-version`)

Baaki sab — Prokerala calculation, frontend form, chart display — bilkul same rahega. Architecture isi tarah design kiya gaya hai ki sirf interpretation layer swap ho sake.
