const messageInput = document.getElementById('messageInput');
const imageUpload = document.getElementById('imageUpload');
const previewContainer = document.getElementById('previewContainer');
const fileCountSpan = document.getElementById('fileCount');
const postBtn = document.getElementById('postBtn');
const messagesFeed = document.getElementById('messagesFeed');
const initialMessageElement = messagesFeed.querySelector('.empty-feed');
const initialMessageText = initialMessageElement ? initialMessageElement.textContent.trim() : '';

// --- STATE ---
let messages = initialMessageText
  ? [{ id: 0, text: initialMessageText, images: [], timestamp: '' }]
  : [];
let currentImages = [];   // array of { dataUrl, file }

// --- HELPER: update picture preview & file count ---
function updatePreviewAndCount() {
  previewContainer.innerHTML = '';

  if (currentImages.length === 0) {
    fileCountSpan.textContent = 'no pictures selected';
  } else if (currentImages.length === 1) {
    fileCountSpan.textContent = '1 picture selected';
  } else {
    fileCountSpan.textContent = `${currentImages.length} pictures selected`;
  }

  currentImages.forEach((imageObj, index) => {
    const previewDiv = document.createElement('div');
    previewDiv.className = 'preview-item';

    const img = document.createElement('img');
    img.src = imageObj.dataUrl;
    img.alt = `Picture preview ${index + 1}`;

    const removeBtn = document.createElement('button');
    removeBtn.className = 'remove-image';
    removeBtn.type = 'button';
    removeBtn.textContent = '✕';
    removeBtn.setAttribute('aria-label', 'Remove picture');
    removeBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      currentImages.splice(index, 1);
      updatePreviewAndCount();
    });

    previewDiv.appendChild(img);
    previewDiv.appendChild(removeBtn);
    previewContainer.appendChild(previewDiv);
  });
}

// --- HANDLE FILE UPLOAD ---
imageUpload.addEventListener('change', (event) => {
  const files = event.target.files;
  if (!files || files.length === 0) return;

  const selectedImages = Array.from(files);
  const invalidFiles = selectedImages.filter(file => file.type && !file.type.startsWith('image/'));
  if (invalidFiles.length > 0) {
    alert('Please select picture files only.');
    imageUpload.value = '';
    return;
  }

  const readPromises = selectedImages.map(file => {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = () => {
        if (typeof reader.result !== 'string') {
          reject(new Error('Could not read the selected picture.'));
          return;
        }
        resolve({ dataUrl: reader.result, file });
      };
      reader.onerror = () => {
        reject(reader.error || new Error('Could not read the selected picture.'));
      };
      reader.readAsDataURL(file);
    });
  });

  Promise.all(readPromises)
    .then(results => {
      currentImages = currentImages.concat(results);
      updatePreviewAndCount();
      imageUpload.value = '';
    })
    .catch(error => {
      console.error('Error reading pictures:', error);
      alert('Could not read one or more pictures.');
    });
});

// --- POST MESSAGE ---
postBtn.addEventListener('click', () => {
  const text = messageInput.value.trim();

  if (!text && currentImages.length === 0) {
    alert('Please write a message or add at least one picture.');
    return;
  }

  const imageDataUrls = currentImages.map(image => image.dataUrl);

  const newMessage = {
    id: Date.now() + Math.random(),
    text: text,
    images: imageDataUrls,
    timestamp: new Date().toLocaleString()
  };

  messages.push(newMessage);
  renderMessages();

  messageInput.value = '';
  currentImages = [];
  updatePreviewAndCount();
  imageUpload.value = '';

  messageInput.focus();
});

// --- RENDER MESSAGES FEED ---
function renderMessages() {
  messagesFeed.innerHTML = '';

  if (messages.length === 0) {
    const emptyDiv = document.createElement('div');
    emptyDiv.className = 'empty-feed';
    emptyDiv.textContent = '✨ No messages yet. Write something!';
    messagesFeed.appendChild(emptyDiv);
    return;
  }

  const sortedMessages = [...messages].reverse();

  sortedMessages.forEach(msg => {
    const card = document.createElement('div');
    card.className = 'message-card';

    if (msg.text) {
      const textPara = document.createElement('div');
      textPara.className = 'message-text';
      textPara.textContent = msg.text;
      card.appendChild(textPara);
    }

    if (msg.images && msg.images.length > 0) {
      const imagesContainer = document.createElement('div');
      imagesContainer.className = 'message-images';

      msg.images.forEach(dataUrl => {
        const imageWrapper = document.createElement('div');
        imageWrapper.className = 'message-image';

        const img = document.createElement('img');
        img.src = dataUrl;
        img.alt = 'Posted picture';
        img.loading = 'lazy';

        imageWrapper.appendChild(img);
        imagesContainer.appendChild(imageWrapper);
      });

      card.appendChild(imagesContainer);
    }

    if (msg.timestamp) {
      const metaDiv = document.createElement('div');
      metaDiv.className = 'message-meta';
      metaDiv.textContent = msg.timestamp;
      card.appendChild(metaDiv);
    }

    messagesFeed.appendChild(card);
  });
}

// --- Ctrl+Enter to post ---
messageInput.addEventListener('keydown', (e) => {
  if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') {
    e.preventDefault();
    postBtn.click();
  }
});