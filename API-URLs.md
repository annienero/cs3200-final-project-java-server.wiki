# API Key
getYoutubeApiKey: /api/youtubeApi

# Ratings
findAllRatings: /api/rating

findRatingById: /api/rating/{id}

createRating: /api/review/{reviewId}/rating

updateRating: /api/rating/{ratingId}

deleteRating: /api/rating/{ratingId}
# Reviews

findAllReviews: /api/review

findReviewById: /api/review/{id}

createReview: /api/video/{videoId}/review

updateReview: /api/review/{reviewId}

deleteReview: /api/review/{reviewId}

findAllReviewsForVideo: /api/video/{videoId}/review

findAllReviewsForVideoForUser: /api/user/video/{videoId}/review
# Videos

findAllVideos: /api/video

findAllVideosWithKeyword: /api/video/search/{keyword}

findVideoById: /api/youtube/{youtubeId}

createVideo: /api/video

updateVideo: /api/video/{videoId}

deleteVideo: /api/video/{videoId}
# Users

createUser: /api/user

findAllUsers: /api/user

findUserById: /api/user/{id}

updateUser: /api/user/{id}

findUserByUsername: /api/user/{username}

register: /api/register

login: /api/login

logout: /api/logout

getCurrentUser: /api/profile
