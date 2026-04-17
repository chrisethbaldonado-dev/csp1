<template>
	
<section class="container-fluid text-dark my-5" id="contact">
    <h2>Contact</h2>

    <div class="contact-container">                        
        <div class="row align-items-center mt-4">

        <!-- Map -->
            <div class="map-box col-md-6">
                <iframe src="https://www.google.com/maps?q=Centro+Escolar+University&output=embed" loading="lazy"></iframe>
            </div>

        <!-- Form -->
        <div class="col-md-6">
            <div class="form-box">
                <input type="text" placeholder="First Name M.I. Last Name" required>
            </div>
            <div>
                <input type="email" placeholder="Email" required>
            </div>
            <div>
                <textarea placeholder="Message" required></textarea>
            </div>
            <div class="form-footer">
                <div class="icons">
                    <i class="fab fa-linkedin"></i>
                    <i class="fab fa-github"></i>
                    <i class="fab fa-gitlab"></i>
                    <a href="#modal" class="submit-btn">Submit</a>
                </div>

                <!-- Modal trigger -->
                
            </div>

        </div>
                
        </div>
    </div>

</section>

</template>