# Neura

An AI-powered platform for intelligent conversations, image generation, and community interaction







\# Neura — AI-Powered Creative Platform



Neura is a full-stack AI-powered platform that brings AI conversations and image generation together in one place. Users can interact with AI, generate images from text prompts, explore a community gallery, and manage credits through an integrated payment system.



\## Screenshots



\### Login

!\[Neura Login](frontend/src/assets/neura-login.jpg)



\### Main Interface

!\[Neura Interface](frontend/src/assets/neura%20frontend.jpg)



\### AI Chat

!\[Neura New Chat](frontend/src/assets/neura-new-chat.jpg)



\### Community

!\[Neura Community](frontend/src/assets/neura-community.jpg)



\### Payment Plans

!\[Neura Payment Plans](frontend/src/assets/neura-payment-plans.jpg)



\## Features



\- \*\*AI Chat:\*\* Interact with an AI assistant through a chat interface.

\- \*\*AI Image Generation:\*\* Generate images using text prompts.

\- \*\*Community Gallery:\*\* Explore and share generated images with the community.

\- \*\*User Authentication:\*\* Account registration, login, and protected routes.

\- \*\*Password Reset:\*\* Reset passwords through email-based verification.

\- \*\*Credit System:\*\* Manage credits used for AI features.

\- \*\*Payment Integration:\*\* Stripe integration for credit purchases and payment processing.

\- \*\*Responsive Interface:\*\* Modern interface built with React.



\## Tech Stack



| Layer | Technologies |

|---|---|

| Frontend | React 19, Vite, JavaScript |

| Styling | Tailwind CSS 4, CSS |

| Backend | Node.js, Express 5 |

| Database | MongoDB Atlas, Mongoose |

| AI Chat | Google Gemini API |

| Image Generation | ImageKit |

| Authentication | JSON Web Tokens, bcryptjs |

| Payments | Stripe |

| HTTP Requests | Axios |

| Email | Nodemailer |



\## Project Structure



```text

Neura/

├── frontend/

│   ├── public/

│   └── src/

│       ├── assets/

│       ├── components/

│       ├── context/

│       ├── pages/

│       ├── App.jsx

│       └── main.jsx

│

├── backend/

│   ├── configs/

│   ├── controllers/

│   ├── middleware/

│   ├── models/

│   ├── routes/

│   └── server.js

│

└── README.md

```



\## Getting Started



\### Prerequisites



Make sure you have installed:



\- Node.js and npm

\- MongoDB Atlas account

\- Google Gemini API key

\- ImageKit account

\- Stripe account (for payment features)

\- Email account with SMTP/app-password access (for email features)



\### 1. Clone the Repository



```bash

git clone https://github.com/bhavyakukreja18/Neura.git

cd Neura

```



\### 2. Setup the Backend



```bash

cd backend

npm install

```



Create a `.env` file inside the `backend` directory:



```env

PORT=5000

MONGODB\_URI=your\_mongodb\_connection\_string

GEMINI\_API\_KEY=your\_gemini\_api\_key



IMAGEKIT\_PUBLIC\_KEY=your\_imagekit\_public\_key

IMAGEKIT\_PRIVATE\_KEY=your\_imagekit\_private\_key

IMAGEKIT\_URL\_ENDPOINT=your\_imagekit\_url\_endpoint



JWT\_SECRET=your\_jwt\_secret

FRONTEND\_URL=http://localhost:5173



EMAIL\_USER=your\_email\_address

EMAIL\_PASS=your\_email\_app\_password



STRIPE\_SECRET\_KEY=your\_stripe\_secret\_key

STRIPE\_WEBHOOK\_SECRET=your\_stripe\_webhook\_secret

```



Start the backend server:



```bash

npm run server

```



The backend runs at:



`http://localhost:5000`



\### 3. Setup the Frontend



Open a new terminal:



```bash

cd frontend

npm install

```



Create a `.env` file inside the `frontend` directory:



```env

VITE\_SERVER\_URL=http://localhost:5000

```



Start the frontend:



```bash

npm run dev

```



Open the local URL displayed by Vite, usually:



`http://localhost:5173`



\## Environment Variables



Never commit your `.env` files or expose API keys, database credentials, payment secrets, or JWT secrets.



Replace all placeholder values with your own credentials before running the application.



\## Security



\- Environment variables are used to manage sensitive configuration.

\- `.env` files are excluded from Git using `.gitignore`.

\- Never share private API keys or secret credentials publicly.



\## Future Improvements



\- Improve error handling and loading states.

\- Add more community interaction features.

\- Enhance AI response customization.

\- Improve application performance and accessibility.



\---



\*\*Built with React, Node.js, MongoDB, and AI APIs.\*\*

