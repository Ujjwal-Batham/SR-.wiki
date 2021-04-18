Welcome to the SR- wiki!
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <meta
      name="description"
      content="It is a  web page for visually and physicaly challenged peoples."
    />
    <meta name="keywords" content="clothes,gadgets,Accessories" />
    <meta name="robots" content="INDEX, FOLLOW" />
    <link rel="stylesheet" href="style.css" />
    <link
      href="https://unpkg.com/tailwindcss@^2/dist/tailwind.min.css"
      rel="stylesheet"
    />

    <script type="text/javascript" src=" "></script>

    <title>FILL-IT</title>
  </head>

  <!--header     !-->
  <header class="text-gray-700 body-font">
    <div
      class="container mx-auto flex flex-wrap p-5 flex-col md:flex-row items-center"
    >
      <a
        href="https://www.oneplanetnetwork.org/sites/default/files/spp_0.png"
        class="flex title-font font-medium items-center text-gray-900 mb-4 md:mb-0"
      >
        <img
          alt="team"
          class="w-14 h-14 bg-gray-100 object-cover object-center flex-shrink-0 rounded-full mr-4"
          src="1_XmjjJmPLQ0dF3enF-MxI2g.png"
        />
        <span class="page-name">FILL~IT</span>
      </a>
    </div>
  </header>
  <br />
  <!--- contact us form !-->
  <div id="contact-us">
    <a href="Index.html" class="close">&times;</a>
    <div class="lg:w-1/2 md:w-2/3 mx-auto">
      <h1
        class="sm:text-3xl text-2xl font-medium title-font mb-4 text-gray-900 text-center"
      >
        Details:
      </h1>
      <br /><br />
      <div class="flex flex-wrap -m-2">
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="name" class="leading-7 text-sm text-gray-700"
                >First Name</label
              ></b
            >
            <input
              type="text"
              id="name"
              name="name"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('name')"
              autofocus
              required
            />
          </div>
        </div>
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="Last Name" class="leading-7 text-sm text-gray-700"
                >Last Name
              </label></b
            >
            <input
              type="text"
              id="Last Name"
              name="Last Name"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('Last Name')"
              required
            />
          </div>
        </div>
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="Last Name" class="leading-7 text-sm text-gray-700"
                >Parent Name
              </label></b
            >
            <input
              type="text"
              id="parent Name"
              name="Last Name"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('parent Name')"
              required
            />
          </div>
        </div>

        <div class="p-2 w-1/2">
          <div class="relative">
            <b>
              <label for="Date Of Birth" class="leading-7 text-sm text-gray-700"
                >Date Of Birth
              </label>
            </b>

            <input
              type="Date"
              id="date"
              value=""
              name="Date Of Birth"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('date')"
              required
            />
          </div>
        </div>
        <div class="p-2 w-1/2">
          <div class="relative">
            <b>
              <label for="Contact No." class="leading-7 text-sm text-gray-700"
                >Contact No.</label
              ></b
            >
            <input
              type="Contact No."
              id="phone"
              name="Contact No."
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('phone')"
              required
            />
          </div>
        </div>
        <div class="p-2 w-1/2">
          <div class="relative">
            <b>
              <label for="Contact No." class="leading-7 text-sm text-gray-700"
                >Whatsapp No.</label
              ></b
            >
            <input
              type="Contact No."
              id="whatsapp"
              name="Contact No."
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('whatsapp')"
              required
            />
          </div>
        </div>

        <div class="p-2 w-1/2">
          <div class="relative">
            <b>
              <label for="email" class="leading-7 text-sm text-gray-700"
                >Email</label
              ></b
            >
            <input
              type="email"
              id="email"
              name="email"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('email')"
              required
            />
          </div>
        </div>
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="name" class="leading-7 text-sm text-gray-700"
                >Country Name</label
              ></b
            >
            <input
              type="text"
              id="counter"
              name="name"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('country')"
              autofocus
              required
            />
          </div>
        </div>
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="name" class="leading-7 text-sm text-gray-700"
                >City Name</label
              ></b
            >
            <input
              type="text"
              id="city"
              name="name"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('city')"
              autofocus
              required
            />
          </div>
        </div>
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="Address" class="leading-7 text-sm text-gray-700"
                >Address</label
              ></b
            >
            <textarea
              id="Address"
              name="Address"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 h-18 text-base outline-none text-gray-700 py-1 px-3 resize-none leading-6 transition-colors duration-200 ease-in-out"
              onclick="startDictation('Address')"
              required
            ></textarea>
          </div>
        </div>
        <div class="p-3 w-1/2">
          <div class="relative">
            <b>
              <label for="Landmark" class="leading-7 text-sm text-gray-700"
                >Landmark</label
              ></b
            >
            <input
              type="Landmark"
              id="Landmark"
              name="Landmark"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('Landmark')"
              required
            />
          </div>
        </div>
        <div class="p-2 w-1/2">
          <div class="relative">
            <b>
              <label for="Pin code" class="leading-7 text-sm text-gray-700"
                >Zip/Pin Code</label
              >
            </b>

            <input
              type="Contact No."
              id="number"
              value=""
              name="pin code"
              class="w-full bg-gray-100 rounded border border-gray-300 focus:border-blue-500 text-base outline-none text-gray-700 py-1 px-3 leading-8 transition-colors duration-200 ease-in-out"
              onclick="startDictation('number')"
              required
            />
          </div>
        </div>
      </div>
      <br />
      <input type="checkbox" name="terms-privacy" required /> By creating an
      account you agree to our
      <a href="#" class="terms-privacy">Terms & Privacy</a>
      <a href="thnx.jpg"
        ><input type="submit" value="submit" class="submit-btn"
      /></a>
    </div>
  </div>
  <br /><br /><br /><br /><br /><br /><br />

  <footer class="text-gray-700 body-font">
    <div
      class="container px-5 py-8 mx-auto flex items-center sm:flex-row flex-col"
    >
      <p class="text-gray-600 text-sm text-center sm:text-left">
        COPYRIGHT @2020, All rights are reserved.—
        <a
          href="https://github.com/Slv1-webpage"
          rel="noopener
        noreferrer"
          class="text-gray-700 ml-1"
          target="_blank"
          >@s.l.v Group</a
        >
      </p>
      <span
        class="inline-flex sm:ml-auto sm:mt-0 mt-2 justify-center sm:justify-start"
      >
        <a class="text-gray-500">
          <a href="https://www.facebook.com/ITMGOIGWALIOR/">
            <svg
              fill="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              class="w-5 h-5"
              viewbox="0
            0 24 24"
            >
              <path
                d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0
              011-1h3z"
              ></path>
            </svg> </a
        ></a>
        <a class="ml-3 text-gray-500">
          <a href="https://twitter.com/ITMUniversity">
            <svg
              fill="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              class="w-5 h-5"
              viewbox="0
            0 24 24"
            >
              <path
                d="M23 3a10.9 10.9 0 01-3.14 1.53 4.48 4.48 0 00-7.86
              3v1A10.66 10.66 0 013 4s-4 9 5 13a11.64 11.64 0 01-7 2c9 5 20 0
              20-11.5a4.5 4.5 0 00-.08-.83A7.72 7.72 0 0023 3z"
              ></path>
            </svg> </a
        ></a>
        <a class="ml-3 text-gray-500">
          <a href="https://www.instagram.com/s.l.v.upmanyu/?hl=en">
            <svg
              fill="none"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              class="w-5 h-5"
              viewbox="0
            0 24 24"
            >
              <rect width="20" height="20" x="2" y="2" rx="5" ry="5"></rect>
              <path
                d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37zm1.5-4.87h.01"
              ></path>
            </svg> </a
        ></a>
        <a class="ml-3 text-gray-500">
          <a href="https://www.linkedin.com/in/viveksharma5u/">
            <svg
              fill="currentColor"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="0"
              class="w-5 h-5"
              viewbox="0
            0 24 24"
            >
              <path
                stroke="none"
                d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0
              00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z"
              ></path>
              <circle cx="4" cy="4" r="2" stroke="none"></circle>
            </svg> </a
        ></a>
      </span>
    </div>
  </footer>

  <script>
    function startDictation(x) {
      if (window.hasOwnProperty("webkitSpeechRecognition")) {
        var recognition = new webkitSpeechRecognition();

        recognition.continuous = false;
        recognition.interimResults = false;

        recognition.lang = "en-Us";
        recognition.start();
        recognition.onresult = function (e) {
          if (x == "  " || x == "  ") {
            document.getElementById(x).value = parseInt(
              e.results[0][0].transcript
            );
            recognition.stop();
          } else {
            document.getElementById(x).value = e.results[0][0].transcript;
            recognition.stop();
          }
        };

        recognition.onerror = function (e) {
          recognition.stop();
        };
      }
    }
  </script>
</html>
