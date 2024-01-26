```JavaScript
function blobsFunctionality() {
  const blobs = document.querySelectorAll(".blob");

  blobs.forEach((blob, index) => {
    blob.addEventListener("click", () => {
      // code for event logic

      blob.classList.add("blobClicked" + (index + 1));
      blob.classList.add("clickedBlob");
      blob.querySelector(".blobText").style.display = "flex";
    });
  });
}


export function scroll () {
    const scrollToTopButton = document.getElementById('to-the-top-button');
    if (document.body.scrollTop > 400 || document.documentElement.scrollTop > 400) {
        scrollToTopButton.style.display = "flex";
	} else {
            scrollToTopButton.style.display = "none";
	}
    }
	
export function scrollToTopFunction (event) {
    document.documentElement.scrollTop = 0;
    event.preventDefault();
}


export function iconAnimation (e) {
    e.preventDefault();
	
    $('.logo').addClass('logoAnimation')
	
    if (this.href) {
        var target = this.href;
        setTimeout(function(){
            window.location = target;
        }, 1000);
    }
}

```